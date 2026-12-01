EJECUCION 20261130_2306

RESUMEN
Equity final: 1055.43 (+5.5%)
Max drawdown: -2.6%
Pares vistos: 5674, pasan filtros: 12
Operaciones cerradas: 3, ganadoras: 2
Ganancia media: +36.7%, perdida media: -4.9%
Motivos de descarte:
   4997  volumen 1h < 50k$
    615  sin par en DexScreener
     37  red de insiders detectada
     26  top 10 holders > 20%
     20  riesgo critico segun RugCheck
      7  mint no revocado
      3  LP no bloqueado
      3  freeze authority activo
      2  score 0.21 < 0.60
      1  dev vinculado a rugs
      1  score 0.51 < 0.60
      1  score 0.48 < 0.60
      1  score 0.44 < 0.60
      1  score 0.14 < 0.60
      1  score 0.49 < 0.60
      1  score 0.43 < 0.60
      1  score 0.42 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               2421
  evaluaciones con precio:     5059
  con volumen >= 50k$:         62
  pasan filtros de seguridad:  12
  aprobados por el Analyst:    3
  compras simuladas:           3

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 14  media   -13%  mediana    +0%  descartado: top 10 holders > 20%  (a 60 min)
  n= 13  media   -13%  mediana    -2%  descartado: red de insiders detectada  (a 60 min)
  n=  9  media   -20%  mediana    -2%  descartado: red de insiders detectada  (a 180 min)
  n=  8  media   -17%  mediana    -3%  descartado: score bajo  (a 60 min)
  n=  6  media   -17%  mediana   -17%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n=  6  media    -1%  mediana    -1%  descartado: mint no revocado  (a 60 min)
  n=  5  media   -22%  mediana   -20%  descartado: riesgo critico segun RugCheck  (a 180 min)
  n=  5  media   -46%  mediana   -68%  descartado: top 10 holders > 20%  (a 180 min)
  n=  4  media    +1%  mediana    +1%  descartado: mint no revocado  (a 180 min)
  n=  3  media   -61%  mediana   -97%  operado  (a 60 min)
  n=  3  media   -91%  mediana   -97%  operado  (a 180 min)
  n=  3  media    +1%  mediana    +1%  descartado: score bajo  (a 180 min)
  n=  1  media   -17%  mediana   -17%  descartado: dev vinculado a rugs  (a 60 min)
  n=  1  media   -16%  mediana   -16%  descartado: dev vinculado a rugs  (a 180 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 2421, "evaluaciones": 5059, "con_volumen": 62, "rugcheck_llamadas": 62, "ws_reconexiones": 2, "sin_par": 615, "error_red": 1}
known muestra: [["3HVm3toFbpKeRbERS1wpdBuhiessbm3De16um2tUCwnN", {"name": "Pump Fun AMM", "type": "AMM"}], ["5z64cBEcgyraUn4VTWtKWTsUJPzd8uE427zm8Uga12Bg", {"name": "Creator", "type": "CREATOR"}], ["8kGWPo31Ed8sP1BQZEbHEUSDgUhS222wRZhGRQDU1JXW", {"name": "Pump Fun", "type": "AMM"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Low Liquidity": "warn", "Mint Authority still enabled": "danger", "Permanent Control Enabled": "danger", "Freeze Authority still enabled": "danger", "Large Amount of LP Unlocked": "danger", "Low amount of LP Providers": "warn", "Mutable metadata": "warn", "Creator history of rugged tokens": "danger", "High market cap per holder": "warn", "Top 10 holders high ownership": "danger", "Single holder ownership": "danger", "High holder concentration": "warn", "Missing file metadata": "warn"}
rugcheck holder0: {"address": "2sqGBqZx2LyN2H4ehMzXgtjzucrhCuCe6N3q77x9Z6QV", "amount": 6259731469340, "decimals": 6, "pct": 0.6571324917344818, "uiAmount": 6259731.46934, "uiAmountString": "6259731.46934", "owner": "GBNRsw5nLwYDJ7vKgKchFfrspJSfshNj42vC6amMSPdV", "insider": false}