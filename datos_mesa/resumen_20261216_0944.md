EJECUCION 20261216_0944

RESUMEN
Equity final: 1000.00 (+0.0%)
Max drawdown: 0.0%
Pares vistos: 5153, pasan filtros: 6
Operaciones cerradas: 0, ganadoras: 0
Ganancia media: +0.0%, perdida media: +0.0%
Motivos de descarte:
   4099  volumen 1h < 50k$
   1013  sin par en DexScreener
     17  riesgo critico segun RugCheck
     17  red de insiders detectada
     14  top 10 holders > 20%
      4  mint no revocado
      4  dev vinculado a rugs
      3  sin datos de seguridad (no se opera)
      2  score 0.16 < 0.60
      1  score 0.27 < 0.60
      1  score 0.34 < 0.60
      1  score 0.44 < 0.60
      1  score 0.24 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               2474
  evaluaciones con precio:     4140
  con volumen >= 50k$:         41
  pasan filtros de seguridad:  6
  aprobados por el Analyst:    0
  compras simuladas:           0

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n=  8  media    +3%  mediana    +5%  descartado: red de insiders detectada  (a 60 min)
  n=  6  media   -73%  mediana   -70%  descartado: top 10 holders > 20%  (a 60 min)
  n=  3  media    -6%  mediana    +0%  descartado: sin datos de seguridad (no se opera)  (a 60 min)
  n=  3  media    -4%  mediana    -2%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n=  3  media   -55%  mediana   -63%  descartado: score bajo  (a 60 min)
  n=  2  media    -0%  mediana    -0%  descartado: mint no revocado  (a 60 min)
  n=  2  media    -9%  mediana    -9%  descartado: sin datos de seguridad (no se opera)  (a 180 min)
  n=  2  media    -1%  mediana    -1%  descartado: riesgo critico segun RugCheck  (a 180 min)
  n=  2  media   -65%  mediana   -65%  descartado: top 10 holders > 20%  (a 180 min)
  n=  2  media   -12%  mediana   -12%  descartado: dev vinculado a rugs  (a 60 min)
  n=  1  media    -2%  mediana    -2%  descartado: mint no revocado  (a 180 min)
  n=  1  media   -66%  mediana   -66%  descartado: score bajo  (a 180 min)
  n=  1  media    -1%  mediana    -1%  descartado: red de insiders detectada  (a 180 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 2474, "evaluaciones": 4140, "sin_par": 1013, "con_volumen": 41, "rugcheck_llamadas": 44, "http_400": 4, "ws_reconexiones": 1}
known muestra: [["2wmVCSfPxGPjrnMMn7rchp4uaeoTqN39mXFC2zhPdri9", {"name": "Creator", "type": "CREATOR"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Low Liquidity": "danger", "Mint Authority still enabled": "danger", "Single holder ownership": "warn", "High holder concentration": "warn", "Missing file metadata": "warn", "Mutable metadata": "warn", "Creator history of rugged tokens": "danger", "Low amount of LP Providers": "warn"}
rugcheck holder0: null