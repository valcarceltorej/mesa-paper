EJECUCION 20261201_2340

RESUMEN
Equity final: 1000.00 (+0.0%)
Max drawdown: 0.0%
Pares vistos: 5058, pasan filtros: 8
Operaciones cerradas: 0, ganadoras: 0
Ganancia media: +0.0%, perdida media: +0.0%
Motivos de descarte:
   4372  volumen 1h < 50k$
    544  sin par en DexScreener
    120  red de insiders detectada
    103  top 10 holders > 20%
     36  riesgo critico segun RugCheck
     19  mint no revocado
     15  LP no bloqueado
     15  freeze authority activo
      2  sin datos de seguridad (no se opera)
      1  score 0.41 < 0.60
      1  score 0.32 < 0.60
      1  score 0.42 < 0.60
      1  score 0.46 < 0.60
      1  score 0.52 < 0.60
      1  score 0.40 < 0.60
      1  score 0.48 < 0.60
      1  score 0.53 < 0.60
      1  dev vinculado a rugs

EMBUDO (de arriba abajo)
  tokens vistos:               2072
  evaluaciones con precio:     4514
  con volumen >= 50k$:         143
  pasan filtros de seguridad:  8
  aprobados por el Analyst:    0
  compras simuladas:           0

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 42  media   -12%  mediana    +1%  descartado: top 10 holders > 20%  (a 60 min)
  n= 23  media    -4%  mediana    -1%  descartado: red de insiders detectada  (a 60 min)
  n= 17  media    -4%  mediana    -1%  descartado: red de insiders detectada  (a 180 min)
  n= 14  media +143827%  mediana    +1%  descartado: mint no revocado  (a 60 min)
  n=  8  media   -17%  mediana    -4%  descartado: score bajo  (a 60 min)
  n=  6  media   -15%  mediana    -0%  descartado: score bajo  (a 180 min)
  n=  5  media +394671%  mediana    -0%  descartado: mint no revocado  (a 180 min)
  n=  5  media   -55%  mediana   -66%  descartado: top 10 holders > 20%  (a 180 min)
  n=  3  media    -1%  mediana    -1%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n=  2  media    -3%  mediana    -3%  descartado: riesgo critico segun RugCheck  (a 180 min)
  n=  2  media    +0%  mediana    +0%  descartado: sin datos de seguridad (no se opera)  (a 60 min)
  n=  1  media   +17%  mediana   +17%  descartado: volumen 1h < 50k$  (a 60 min)
  n=  1  media   -97%  mediana   -97%  descartado: volumen 1h < 50k$  (a 180 min)
  n=  1  media    -0%  mediana    -0%  descartado: dev vinculado a rugs  (a 60 min)
  sin datos de precio posterior: 3

DIAGNOSTICO
{"tokens_vistos": 2072, "ws_reconexiones": 6, "evaluaciones": 4514, "con_volumen": 143, "rugcheck_llamadas": 143, "sin_par": 544, "error_red": 4}
known muestra: [["12yYNaeVkT8axYJ5Pj6pLhG85FXh558ar5ZPXCtbn2ZH", {"name": "Orca AMM", "type": "AMM"}], ["7nZCPaLVSkMDSP9sGnM9uBPEV4ES4QbLJrxA7ExLJ1fJ", {"name": "Raydium Locker", "type": "LOCKER"}], ["B4UdLnvzCrnfRndLdgGTYZjcKTDsaFKB54cmKb2GoSne", {"name": "Raydium Locker", "type": "LOCKER"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Mint Authority still enabled": "danger", "Permanent Control Enabled": "danger", "Freeze Authority still enabled": "danger", "Large Amount of LP Unlocked": "danger", "Top 10 holders high ownership": "danger", "Single holder ownership": "danger", "Low Liquidity": "danger", "High ownership": "danger", "Mutable metadata": "warn", "Low amount of LP Providers": "warn", "Fee config enabled": "warn", "Copycat token": "warn", "Creator history of rugged tokens": "danger", "High holder concentration": "warn", "Missing file metadata": "warn"}
rugcheck holder0: {"address": "HCnmC1pGUqJUZZgLeJ6kPFENqs2bsyD4aq1Rv3Z3GeQn", "amount": 1972276643675, "decimals": 8, "pct": 61.18348538257159, "uiAmount": 19722.76643675, "uiAmountString": "19722.76643675", "owner": "S7vYFFWH6BjJyEsdrPQpqpYTqLTrPRK6KW3VwsJuRaS", "insider": false}