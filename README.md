# sql-analise-credito-limite-cliente
Procedure SQL para validação de limite de crédito e solicitação de liberação

CREATE   PROCEDURE sankhya.AD_STP_LIM_10_PCT
(
    @P_NUNOTA     INT,
    @P_SUCESSO   VARCHAR(1) OUTPUT,
    @P_MENSAGEM  VARCHAR(4000) OUTPUT,
    @P_CODUSULIB INT OUTPUT
)
AS
BEGIN
    SET NOCOUNT ON;

    DECLARE 
        @V_CODPARC    INT,
        @V_LIMCRED    DECIMAL(15,2),
        @V_VLRPEDIDO  DECIMAL(15,2),
        @V_FIN_ABERTO DECIMAL(15,2),
        @V_TOTAL      DECIMAL(15,2),
        @V_LIMITE_10  DECIMAL(15,2);

    /* =========================
       PEDIDO ATUAL
       ========================= */
    SELECT 
        @V_CODPARC   = CAB.CODPARC,
        @V_VLRPEDIDO = CAB.VLRNOTA
    FROM TGFCAB CAB
    WHERE CAB.NUNOTA = @P_NUNOTA
      AND CAB.TIPMOV = 'P';   -- pedido de venda

    /* =========================
       LIMITE DO CLIENTE
       ========================= */
    SELECT 
        @V_LIMCRED = ISNULL(PAR.LIMCRED,0)
    FROM TGFPAR PAR
    WHERE PAR.CODPARC = @V_CODPARC;

    /* =========================
       REGRA: CLIENTE SEM LIMITE NÃO BLOQUEIA
       ========================= */
    IF ISNULL(@V_LIMCRED,0) = 0
    BEGIN
        SET @P_SUCESSO   = 'S';
        SET @P_MENSAGEM  = 'Cliente sem limite de crédito cadastrado.';
        SET @P_CODUSULIB = NULL;
        RETURN;
    END

    /* =========================
       FINANCEIRO EM ABERTO
       (EXCLUINDO O PEDIDO ATUAL)
       ========================= */
    SELECT 
        @V_FIN_ABERTO = ISNULL(SUM(FIN.VLRDESDOB),0)
    FROM TGFFIN FIN
    WHERE FIN.CODPARC = @V_CODPARC
      AND FIN.RECDESP = 1              -- a receber
      AND FIN.DHBAIXA IS NULL          -- não baixado
      AND (FIN.VLRBAIXA IS NULL OR FIN.VLRBAIXA = 0)
      AND FIN.NUNOTA <> @P_NUNOTA;     -- 🔥 evita duplicação

    /* =========================
       TOTAL COMPROMETIDO
       ========================= */
    SET @V_TOTAL = 
          ISNULL(@V_FIN_ABERTO,0)
        + ISNULL(@V_VLRPEDIDO,0);

    /* =========================
       LIMITE + 20%
       ========================= */
    SET @V_LIMITE_10 = ISNULL(@V_LIMCRED,0) * 1.10;

    /* =========================
       VALIDAÇÃO
       ========================= */
    IF (@V_TOTAL > @V_LIMITE_10)
    BEGIN
        SET @P_SUCESSO   = 'N';
        SET @P_MENSAGEM  =
            'Limite de crédito excedido.' + CHAR(13) +
            'Financeiro em aberto: R$ ' + CAST(@V_FIN_ABERTO AS VARCHAR(50)) + CHAR(13) +
            'Pedido atual: R$ ' + CAST(@V_VLRPEDIDO AS VARCHAR(50)) + CHAR(13) +
            'Total comprometido: R$ ' + CAST(@V_TOTAL AS VARCHAR(50)) + CHAR(13) +
            'Limite + 10%: R$ ' + CAST(@V_LIMITE_10 AS VARCHAR(50));

        SET @P_CODUSULIB = 0; -- usuário liberador
    END
    ELSE
    BEGIN
        SET @P_SUCESSO   = 'S';
        SET @P_MENSAGEM  = 'Dentro do limite de crédito.';
        SET @P_CODUSULIB = NULL;
    END
END;
