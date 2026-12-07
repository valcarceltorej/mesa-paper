EJECUCION 20261206_2244

RESUMEN
Equity final: 982.15 (-1.8%)
Max drawdown: -1.9%
Pares vistos: 5348, pasan filtros: 19
Operaciones cerradas: 1, ganadoras: 0
Ganancia media: +0.0%, perdida media: -22.3%
Motivos de descarte:
   4522  volumen 1h < 50k$
    775  sin par en DexScreener
     21  top 10 holders > 20%
     18  riesgo critico segun RugCheck
     12  red de insiders detectada
      6  mint no revocado
      4  score 0.48 < 0.60
      3  dev vinculado a rugs
      3  freeze authority activo
      2  score 0.18 < 0.60
      2  score 0.30 < 0.60
      1  score 0.13 < 0.60
      1  score 0.31 < 0.60
      1  score 0.32 < 0.60
      1  score 0.49 < 0.60
      1  score 0.22 < 0.60
      1  score 0.33 < 0.60
      1  score 0.27 < 0.60
      1  score 0.16 < 0.60
      1  score 0.10 < 0.60
      1  score 0.45 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               2180
  evaluaciones con precio:     4573
  con volumen >= 50k$:         51
  pasan filtros de seguridad:  19
  aprobados por el Analyst:    1
  compras simuladas:           1

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 15  media    +5%  mediana    -5%  descartado: score bajo  (a 60 min)
  n= 13  media   -58%  mediana   -61%  descartado: top 10 holders > 20%  (a 60 min)
  n= 11  media   -24%  mediana   -19%  descartado: score bajo  (a 180 min)
  n=  9  media   -63%  mediana   -74%  descartado: top 10 holders > 20%  (a 180 min)
  n=  6  media    -0%  mediana    -0%  descartado: mint no revocado  (a 60 min)
  n=  5  media    -1%  mediana    -2%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n=  4  media   -22%  mediana    -7%  descartado: red de insiders detectada  (a 60 min)
  n=  4  media    +0%  mediana    +0%  descartado: mint no revocado  (a 180 min)
  n=  3  media    -8%  mediana    -3%  descartado: riesgo critico segun RugCheck  (a 180 min)
  n=  3  media   -33%  mediana    +0%  descartado: red de insiders detectada  (a 180 min)
  n=  1  media  +250%  mediana  +250%  operado  (a 60 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 2180, "evaluaciones": 4573, "con_volumen": 51, "rugcheck_llamadas": 51, "sin_par": 775, "ws_reconexiones": 2}
known muestra: [["2pD9VFkLPyRvTBRBcyq9wo6NWk8EEVf4i61EZTUPhvXN", {"name": "Pump Fun", "type": "AMM"}], ["4VTW6Lzr673YrB1LyyupR849TffrxpeBcVsffn2ikZ9y", {"name": "Creator", "type": "CREATOR"}], ["59EWfghfk3DKSGWW9z87De6SS4T2HnNCEsrtvsNxtYAV", {"name": "Printr Stake Pool", "type": "LOCKER"}]]
websocket: server rejected WebSocket connection: HTTP 502
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Low Liquidity": "danger", "Creator history of rugged tokens": "danger", "Mint Authority still enabled": "danger", "Permanent Control Enabled": "danger", "Freeze Authority still enabled": "danger", "Single holder ownership": "danger", "High holder concentration": "warn", "Mutable metadata": "warn", "Missing file metadata": "warn", "Top 10 holders high ownership": "danger", "High ownership": "danger"}
rugcheck holder0: {"address": "CNC3keUeuYtwa6cmW371abicRswmwjAesc1eJWfNrV94", "amount": 955206884037009, "decimals": 6, "pct": 99.77451565316669, "uiAmount": 955206884.037009, "uiAmountString": "955206884.037009", "owner": "8YuVrAxdEA3xnbvweiKeWGkQMXRfWJMHDDCbK3rTfg1o", "insider": false}