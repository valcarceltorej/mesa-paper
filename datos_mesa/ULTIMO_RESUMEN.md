EJECUCION 20261231_0220

RESUMEN
Equity final: 1000.00 (+0.0%)
Max drawdown: 0.0%
Pares vistos: 13640, pasan filtros: 5
Operaciones cerradas: 0, ganadoras: 0
Ganancia media: +0.0%, perdida media: +0.0%
Motivos de descarte:
  13260  volumen 1h < 50k$
    317  sin par en DexScreener
     36  red de insiders detectada
     30  top 10 holders > 20%
     27  riesgo critico segun RugCheck
      9  mint no revocado
      4  dev vinculado a rugs
      3  sin datos de seguridad (no se opera)
      2  LP no bloqueado
      1  score 0.37 < 0.60
      1  score 0.38 < 0.60
      1  score 0.43 < 0.60
      1  score 0.17 < 0.60
      1  score 0.45 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               5817
  evaluaciones con precio:     13323
  con volumen >= 50k$:         65
  pasan filtros de seguridad:  5
  aprobados por el Analyst:    0
  compras simuladas:           0

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 19  media    -7%  mediana   -27%  descartado: top 10 holders > 20%  (a 60 min)
  n= 14  media   -24%  mediana   -13%  descartado: red de insiders detectada  (a 60 min)
  n= 11  media   -51%  mediana   -48%  descartado: top 10 holders > 20%  (a 180 min)
  n=  7  media    -0%  mediana    -0%  descartado: mint no revocado  (a 60 min)
  n=  6  media   -15%  mediana   -14%  descartado: red de insiders detectada  (a 180 min)
  n=  5  media    -0%  mediana    -1%  descartado: score bajo  (a 60 min)
  n=  5  media    -7%  mediana    -5%  descartado: score bajo  (a 180 min)
  n=  3  media   -32%  mediana    -8%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n=  3  media    +1%  mediana    +0%  descartado: sin datos de seguridad (no se opera)  (a 60 min)
  n=  3  media   -33%  mediana    -9%  descartado: riesgo critico segun RugCheck  (a 180 min)
  n=  3  media    +1%  mediana    +0%  descartado: sin datos de seguridad (no se opera)  (a 180 min)
  n=  2  media  -100%  mediana  -100%  descartado: LP no bloqueado  (a 60 min)
  n=  2  media   -20%  mediana   -20%  descartado: dev vinculado a rugs  (a 60 min)
  n=  2  media  -100%  mediana  -100%  descartado: LP no bloqueado  (a 180 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 5817, "evaluaciones": 13323, "con_volumen": 65, "rugcheck_llamadas": 74, "sin_par": 317, "http_400": 12, "ws_reconexiones": 1}
known muestra: [["1tF7czBHUB7oxefp6M67a3Pxj57nrgtyRGNfwVrBxwH", {"name": "Pump Fun AMM", "type": "AMM"}], ["2Ng7oKV43UWuLyMG1cVtQHHgi7BodrLsJ4DXRDL1Fip5", {"name": "Pump Fun AMM", "type": "AMM"}], ["6DoSbVQAN3gTPmLc8m9g97auCw4QYuVHCKJPvHynQxeR", {"name": "Creator", "type": "CREATOR"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Low Liquidity": "danger", "Creator history of rugged tokens": "danger", "Copycat token": "warn", "Mint Authority still enabled": "danger", "Large Amount of LP Unlocked": "danger", "Top 10 holders high ownership": "danger", "Single holder ownership": "danger", "High ownership": "danger", "Low amount of LP Providers": "warn", "Mutable metadata": "warn", "High holder concentration": "warn", "Missing file metadata": "warn"}
rugcheck holder0: {"address": "7HLxLKXqUSB1kU7AhuBCqwCCqvy1xbdme6g6AHCNsu5g", "amount": 457663112124362, "decimals": 6, "pct": 48.68567984189218, "uiAmount": 479297913.550715, "uiAmountString": "457663112.124362", "owner": "2Ng7oKV43UWuLyMG1cVtQHHgi7BodrLsJ4DXRDL1Fip5", "insider": false}