EJECUCION 20261217_0207

RESUMEN
Equity final: 1000.00 (+0.0%)
Max drawdown: 0.0%
Pares vistos: 6911, pasan filtros: 4
Operaciones cerradas: 0, ganadoras: 0
Ganancia media: +0.0%, perdida media: +0.0%
Motivos de descarte:
   6432  volumen 1h < 50k$
    444  sin par en DexScreener
     24  red de insiders detectada
     17  top 10 holders > 20%
     14  riesgo critico segun RugCheck
      4  mint no revocado
      2  score 0.58 < 0.60
      2  dev vinculado a rugs
      1  sin datos de seguridad (no se opera)
      1  score 0.29 < 0.60
      1  score 0.51 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               3089
  evaluaciones con precio:     6467
  con volumen >= 50k$:         36
  pasan filtros de seguridad:  4
  aprobados por el Analyst:    0
  compras simuladas:           0

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 10  media    -2%  mediana    -3%  descartado: red de insiders detectada  (a 60 min)
  n=  9  media   -13%  mediana   -14%  descartado: red de insiders detectada  (a 180 min)
  n=  7  media   -57%  mediana   -76%  descartado: top 10 holders > 20%  (a 60 min)
  n=  5  media   -61%  mediana   -77%  descartado: top 10 holders > 20%  (a 180 min)
  n=  4  media    -0%  mediana    -0%  descartado: mint no revocado  (a 60 min)
  n=  3  media   -69%  mediana   -97%  descartado: score bajo  (a 60 min)
  n=  3  media    -2%  mediana    +0%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n=  2  media   -97%  mediana   -97%  descartado: score bajo  (a 180 min)
  n=  2  media    +1%  mediana    +1%  descartado: mint no revocado  (a 180 min)
  n=  1  media    +0%  mediana    +0%  descartado: sin datos de seguridad (no se opera)  (a 60 min)
  n=  1  media    +0%  mediana    +0%  descartado: sin datos de seguridad (no se opera)  (a 180 min)
  n=  1  media   -13%  mediana   -13%  descartado: riesgo critico segun RugCheck  (a 180 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 3089, "evaluaciones": 6467, "con_volumen": 36, "rugcheck_llamadas": 36, "sin_par": 444, "ws_reconexiones": 1}
known muestra: [["4vzenH2VqvB2fBgGYgTT1nDemEskbkTH2GEhbhFVJgqT", {"name": "Creator", "type": "CREATOR"}], ["7VNRB1o6zjapWvcSrSQDhBeaVdVntCAuv94yGamT91P9", {"name": "Pump Fun AMM", "type": "AMM"}], ["ANbnHYfsFajq15VS6n93wBwjn1GcFU7e3dLXfEnhnRnR", {"name": "Pump Fun AMM", "type": "AMM"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Copycat token": "warn", "Mint Authority still enabled": "danger", "Permanent Control Enabled": "danger", "Freeze Authority still enabled": "danger", "Low Liquidity": "danger", "Mutable metadata": "warn", "High holder concentration": "warn", "Creator history of rugged tokens": "danger"}
rugcheck holder0: {"address": "C2SBVxaEQ5RbLHt8sukr7vXuvWjm6nzdPdWfrX9i2755", "amount": 152903826102343, "decimals": 6, "pct": 15.795206322621775, "uiAmount": 152903826.102343, "uiAmountString": "152903826.102343", "owner": "D9k72sZuWR2antNXh5VrFGLHm2BZrVn4QZdSSBtR8yZu", "insider": false}