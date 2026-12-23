EJECUCION 20261223_0202

RESUMEN
Equity final: 1000.00 (+0.0%)
Max drawdown: 0.0%
Pares vistos: 9599, pasan filtros: 4
Operaciones cerradas: 0, ganadoras: 0
Ganancia media: +0.0%, perdida media: +0.0%
Motivos de descarte:
   9250  volumen 1h < 50k$
    250  sin par en DexScreener
     87  red de insiders detectada
     61  top 10 holders > 20%
     60  riesgo critico segun RugCheck
     35  mint no revocado
      9  dev vinculado a rugs
      5  sin datos de seguridad (no se opera)
      1  score 0.30 < 0.60
      1  score 0.27 < 0.60
      1  score 0.39 < 0.60
      1  score 0.48 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               4215
  evaluaciones con precio:     9349
  con volumen >= 50k$:         100
  pasan filtros de seguridad:  4
  aprobados por el Analyst:    0
  compras simuladas:           0

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 31  media    -1%  mediana    -1%  descartado: mint no revocado  (a 60 min)
  n= 23  media   -57%  mediana   -60%  descartado: top 10 holders > 20%  (a 60 min)
  n= 18  media    -2%  mediana    -1%  descartado: mint no revocado  (a 180 min)
  n= 17  media   -19%  mediana    -6%  descartado: red de insiders detectada  (a 60 min)
  n= 12  media   -49%  mediana   -42%  descartado: top 10 holders > 20%  (a 180 min)
  n= 11  media   -47%  mediana   -50%  descartado: red de insiders detectada  (a 180 min)
  n=  5  media   -11%  mediana    -9%  descartado: dev vinculado a rugs  (a 60 min)
  n=  5  media    +0%  mediana    +0%  descartado: sin datos de seguridad (no se opera)  (a 60 min)
  n=  3  media   +23%  mediana    -2%  descartado: score bajo  (a 60 min)
  n=  3  media   -13%  mediana   -13%  descartado: dev vinculado a rugs  (a 180 min)
  n=  2  media    -7%  mediana    -7%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n=  2  media    -0%  mediana    -0%  descartado: sin datos de seguridad (no se opera)  (a 180 min)
  n=  2  media    -8%  mediana    -8%  descartado: riesgo critico segun RugCheck  (a 180 min)
  n=  1  media   -47%  mediana   -47%  descartado: volumen 1h < 50k$  (a 60 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 4215, "evaluaciones": 9349, "con_volumen": 100, "rugcheck_llamadas": 100, "sin_par": 250, "ws_reconexiones": 2}
known muestra: [["12roZkxXJ3ZEyGeAE4s7Vwqvv2m54QmBvVG8CbzAduja", {"name": "Meteora DAMM v2 Pool", "type": "AMM"}], ["1k49ap2GKHsK9riGVezqQJhfzLBMtzJwaN2QmY4kSK1", {"name": "Meteora DLMM Pool", "type": "AMM"}], ["26FzmyA8bhvHWthWhrnbFGrax3dsvLg5EsPe8zquvAWv", {"name": "Meteora DLMM Pool", "type": "AMM"}]]
websocket: server rejected WebSocket connection: HTTP 502
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Mint Authority still enabled": "danger", "Mutable metadata": "warn", "High market cap per holder": "warn", "Top 10 holders high ownership": "danger", "Single holder ownership": "danger", "High ownership": "danger", "Low Liquidity": "danger", "Creator history of rugged tokens": "danger", "Permanent Control Enabled": "danger", "Freeze Authority still enabled": "danger"}
rugcheck holder0: {"address": "3pDpC7rRmrPRPvGRaGLJH8wzRUc4B1vHVZ574xPp82BB", "amount": 423650238219, "decimals": 8, "pct": 4.264052040156005, "uiAmount": 4236.50238219, "uiAmountString": "4236.50238219", "owner": "ByiAbN9MJhfQKGK5WJrfgko6XS88qqERQVRLWZTsvyTf", "insider": false}