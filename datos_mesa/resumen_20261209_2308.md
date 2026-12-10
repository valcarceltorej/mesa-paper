EJECUCION 20261209_2308

RESUMEN
Equity final: 1006.96 (+0.7%)
Max drawdown: -2.5%
Pares vistos: 6323, pasan filtros: 7
Operaciones cerradas: 2, ganadoras: 1
Ganancia media: +37.3%, perdida media: -27.8%
Motivos de descarte:
   5799  volumen 1h < 50k$
    469  sin par en DexScreener
     40  top 10 holders > 20%
     36  red de insiders detectada
     21  riesgo critico segun RugCheck
     16  mint no revocado
      3  freeze authority activo
      1  score 0.38 < 0.60
      1  dev vinculado a rugs
      1  score 0.32 < 0.60
      1  score 0.31 < 0.60
      1  sin datos de seguridad (no se opera)
      1  score 0.36 < 0.60
      1  score 0.30 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               2596
  evaluaciones con precio:     5854
  con volumen >= 50k$:         55
  pasan filtros de seguridad:  7
  aprobados por el Analyst:    2
  compras simuladas:           2

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 23  media    -7%  mediana    -4%  descartado: top 10 holders > 20%  (a 60 min)
  n= 15  media   -12%  mediana    -1%  descartado: top 10 holders > 20%  (a 180 min)
  n= 13  media    -8%  mediana    -1%  descartado: mint no revocado  (a 60 min)
  n=  7  media   -16%  mediana    -2%  descartado: mint no revocado  (a 180 min)
  n=  4  media   -52%  mediana   -51%  descartado: score bajo  (a 60 min)
  n=  3  media   -38%  mediana   -22%  descartado: score bajo  (a 180 min)
  n=  2  media    -6%  mediana    -6%  descartado: red de insiders detectada  (a 60 min)
  n=  2  media   -98%  mediana   -98%  operado  (a 60 min)
  n=  1  media    -8%  mediana    -8%  descartado: dev vinculado a rugs  (a 60 min)
  n=  1  media    +2%  mediana    +2%  descartado: sin datos de seguridad (no se opera)  (a 60 min)
  n=  1  media   -14%  mediana   -14%  descartado: dev vinculado a rugs  (a 180 min)
  n=  1  media   -32%  mediana   -32%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n=  1  media    +0%  mediana    +0%  descartado: red de insiders detectada  (a 180 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 2596, "evaluaciones": 5854, "con_volumen": 55, "rugcheck_llamadas": 59, "ws_reconexiones": 2, "sin_par": 469, "http_400": 3, "error_red": 2}
known muestra: [["14LzhN84riDzwGsfbFfgcGdfZsFMpiHmKTrnfs2DB5Ns", {"name": "Meteora DAMM v2 Position", "type": "AMM"}], ["14ZtUcTmnHBdQ8kvx5yXfyR5xfYKjW1V1qqc8DpAM56q", {"name": "Orca AMM", "type": "AMM"}], ["14fChaT7qDxAqYLSxpPrWp264t9dNMJ7wvNUDSfJzQXo", {"name": "Meteora DAMM v2 Position", "type": "AMM"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Mint Authority still enabled": "danger", "Single holder ownership": "danger", "High holder concentration": "warn", "Missing file metadata": "warn", "Mutable metadata": "warn", "Top 10 holders high ownership": "danger", "Permanent Control Enabled": "danger", "Freeze Authority still enabled": "danger", "Creator history of rugged tokens": "danger", "Low Liquidity": "danger"}
rugcheck holder0: {"address": "FgpXg2J3TzSs7w3WGYYE7aWePdrxBVLCXSxmAKnCZNtZ", "amount": 144087563696, "decimals": 8, "pct": 55.20115821925238, "uiAmount": 1440.87563696, "uiAmountString": "1440.87563696", "owner": "AVzP2GeRmqGphJsMxWoqjpUifPpCret7LqWhD8NWQK49", "insider": false}