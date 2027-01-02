EJECUCION 20270102_0231

RESUMEN
Equity final: 1000.00 (+0.0%)
Max drawdown: 0.0%
Pares vistos: 8789, pasan filtros: 12
Operaciones cerradas: 0, ganadoras: 0
Ganancia media: +0.0%, perdida media: +0.0%
Motivos de descarte:
   7899  volumen 1h < 50k$
    786  sin par en DexScreener
     75  red de insiders detectada
     69  top 10 holders > 20%
     33  riesgo critico segun RugCheck
     25  mint no revocado
      2  score 0.24 < 0.60
      2  score 0.46 < 0.60
      2  LP no bloqueado
      2  score 0.41 < 0.60
      1  score 0.44 < 0.60
      1  score 0.51 < 0.60
      1  score 0.28 < 0.60
      1  score 0.47 < 0.60
      1  score 0.45 < 0.60
      1  score 0.53 < 0.60
      1  dev vinculado a rugs

EMBUDO (de arriba abajo)
  tokens vistos:               4060
  evaluaciones con precio:     8003
  con volumen >= 50k$:         107
  pasan filtros de seguridad:  12
  aprobados por el Analyst:    0
  compras simuladas:           0

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 31  media    +0%  mediana    -1%  descartado: top 10 holders > 20%  (a 60 min)
  n= 21  media    -6%  mediana    -1%  descartado: mint no revocado  (a 60 min)
  n= 21  media   -26%  mediana   -22%  descartado: red de insiders detectada  (a 60 min)
  n= 18  media   -29%  mediana   -23%  descartado: red de insiders detectada  (a 180 min)
  n= 11  media   +21%  mediana    -2%  descartado: score bajo  (a 60 min)
  n= 10  media   -11%  mediana    -2%  descartado: top 10 holders > 20%  (a 180 min)
  n=  7  media    -5%  mediana    -5%  descartado: mint no revocado  (a 180 min)
  n=  7  media   -32%  mediana   -20%  descartado: score bajo  (a 180 min)
  n=  2  media    +6%  mediana    +6%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n=  2  media  -100%  mediana  -100%  descartado: LP no bloqueado  (a 60 min)
  n=  1  media   -87%  mediana   -87%  descartado: volumen 1h < 50k$  (a 60 min)
  n=  1  media   -89%  mediana   -89%  descartado: volumen 1h < 50k$  (a 180 min)
  n=  1  media   -20%  mediana   -20%  descartado: riesgo critico segun RugCheck  (a 180 min)
  sin datos de precio posterior: 1

DIAGNOSTICO
{"tokens_vistos": 4060, "evaluaciones": 8003, "con_volumen": 107, "rugcheck_llamadas": 107, "sin_par": 786, "ws_reconexiones": 1, "error_red": 1}
known muestra: [["12roZkxXJ3ZEyGeAE4s7Vwqvv2m54QmBvVG8CbzAduja", {"name": "Meteora DAMM v2 Pool", "type": "AMM"}], ["1k49ap2GKHsK9riGVezqQJhfzLBMtzJwaN2QmY4kSK1", {"name": "Meteora DLMM Pool", "type": "AMM"}], ["26FzmyA8bhvHWthWhrnbFGrax3dsvLg5EsPe8zquvAWv", {"name": "Meteora DLMM Pool", "type": "AMM"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Mint Authority still enabled": "danger", "Mutable metadata": "warn", "Creator history of rugged tokens": "danger", "Low Liquidity": "danger", "Large Amount of LP Unlocked": "danger", "Top 10 holders high ownership": "danger", "Single holder ownership": "danger", "High ownership": "danger", "Low amount of LP Providers": "warn", "High market cap per holder": "warn", "High holder concentration": "warn", "Missing file metadata": "warn"}
rugcheck holder0: {"address": "3pDpC7rRmrPRPvGRaGLJH8wzRUc4B1vHVZ574xPp82BB", "amount": 423715985313, "decimals": 8, "pct": 4.3557201184765315, "uiAmount": 4237.15985313, "uiAmountString": "4237.15985313", "owner": "ByiAbN9MJhfQKGK5WJrfgko6XS88qqERQVRLWZTsvyTf", "insider": false}