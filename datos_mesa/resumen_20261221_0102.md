EJECUCION 20261221_0102

RESUMEN
Equity final: 1000.00 (+0.0%)
Max drawdown: 0.0%
Pares vistos: 8410, pasan filtros: 3
Operaciones cerradas: 0, ganadoras: 0
Ganancia media: +0.0%, perdida media: +0.0%
Motivos de descarte:
   8019  volumen 1h < 50k$
    325  sin par en DexScreener
     37  top 10 holders > 20%
     36  red de insiders detectada
     36  riesgo critico segun RugCheck
     17  mint no revocado
      4  dev vinculado a rugs
      3  sin datos de seguridad (no se opera)
      1  score 0.21 < 0.60
      1  score 0.31 < 0.60
      1  score 0.45 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               3539
  evaluaciones con precio:     8085
  con volumen >= 50k$:         68
  pasan filtros de seguridad:  3
  aprobados por el Analyst:    0
  compras simuladas:           0

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 19  media   -31%  mediana   -25%  descartado: top 10 holders > 20%  (a 60 min)
  n= 18  media    -4%  mediana    -2%  descartado: red de insiders detectada  (a 60 min)
  n= 16  media    -0%  mediana    -0%  descartado: mint no revocado  (a 60 min)
  n= 11  media   -11%  mediana    -3%  descartado: red de insiders detectada  (a 180 min)
  n= 11  media   -29%  mediana   -46%  descartado: top 10 holders > 20%  (a 180 min)
  n= 10  media    -0%  mediana    -1%  descartado: mint no revocado  (a 180 min)
  n=  3  media    -2%  mediana    -1%  descartado: score bajo  (a 60 min)
  n=  3  media    +0%  mediana    +0%  descartado: sin datos de seguridad (no se opera)  (a 60 min)
  n=  3  media    -5%  mediana    -6%  descartado: score bajo  (a 180 min)
  n=  2  media    +9%  mediana    +9%  descartado: volumen 1h < 50k$  (a 60 min)
  n=  2  media    +0%  mediana    -0%  descartado: sin datos de seguridad (no se opera)  (a 180 min)
  n=  1  media   -96%  mediana   -96%  descartado: volumen 1h < 50k$  (a 180 min)
  n=  1  media   -11%  mediana   -11%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n=  1  media   -81%  mediana   -81%  descartado: dev vinculado a rugs  (a 60 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 3539, "evaluaciones": 8085, "con_volumen": 68, "rugcheck_llamadas": 68, "sin_par": 325, "ws_reconexiones": 1}
known muestra: [["41ggepsFhgyP1nYPqmAbSWJeLh9zCZ9dtsEKWuk6etfm", {"name": "Printr Stake Pool", "type": "LOCKER"}], ["7UUbwSKAxKHAcCSWEJxbX9e7XdMbAFUrR87mBE6h8fvP", {"name": "Pump Fun AMM", "type": "AMM"}], ["8C7mBtz34pieGZgz9SCcyyCeLEYLrZnpzrCM7etC4YqX", {"name": "Pump Fun", "type": "AMM"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Low Liquidity": "danger", "Mint Authority still enabled": "danger", "Single holder ownership": "danger", "High holder concentration": "warn", "Missing file metadata": "warn", "Mutable metadata": "warn", "Copycat token": "warn", "Low amount of LP Providers": "warn", "Top 10 holders high ownership": "danger", "Creator history of rugged tokens": "danger", "High market cap per holder": "warn", "High ownership": "danger"}
rugcheck holder0: {"address": "EFECiu61fm7MkVALp1Xw4o2qBzwm4ENDGphXHaa32DjJ", "amount": 935252785685773, "decimals": 6, "pct": 96.70670752446694, "uiAmount": 935252785.685773, "uiAmountString": "935252785.685773", "owner": "E591VsqhDDapmQctQW5z3KrZYx52S1ge3hktQ2hySwoi", "insider": false}