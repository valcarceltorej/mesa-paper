EJECUCION 20261215_1558

RESUMEN
Equity final: 991.14 (-0.9%)
Max drawdown: -0.9%
Pares vistos: 39745, pasan filtros: 14
Operaciones cerradas: 1, ganadoras: 0
Ganancia media: +0.0%, perdida media: -11.1%
Motivos de descarte:
  29112  sin par en DexScreener
  10434  volumen 1h < 50k$
    126  top 10 holders > 20%
    126  riesgo critico segun RugCheck
     92  mint no revocado
     84  red de insiders detectada
     13  freeze authority activo
      9  sin datos de seguridad (no se opera)
      3  score 0.38 < 0.60
      2  score 0.29 < 0.60
      2  score 0.54 < 0.60
      2  score 0.26 < 0.60
      1  LP no bloqueado
      1  score 0.52 < 0.60
      1  score 0.18 < 0.60
      1  score 0.47 < 0.60
      1  score 0.10 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               16290
  evaluaciones con precio:     10633
  con volumen >= 50k$:         199
  pasan filtros de seguridad:  14
  aprobados por el Analyst:    1
  compras simuladas:           1

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 73  media +27924%  mediana    +0%  descartado: mint no revocado  (a 60 min)
  n= 43  media    +0%  mediana    -0%  descartado: mint no revocado  (a 180 min)
  n= 37  media    -7%  mediana    -3%  descartado: red de insiders detectada  (a 60 min)
  n= 28  media   +68%  mediana   -33%  descartado: top 10 holders > 20%  (a 60 min)
  n= 17  media   -22%  mediana    -4%  descartado: red de insiders detectada  (a 180 min)
  n= 14  media +270790%  mediana   -48%  descartado: top 10 holders > 20%  (a 180 min)
  n=  7  media   -41%  mediana   -11%  descartado: score bajo  (a 60 min)
  n=  6  media    +0%  mediana    +0%  descartado: sin datos de seguridad (no se opera)  (a 60 min)
  n=  2  media    +0%  mediana    +0%  descartado: sin datos de seguridad (no se opera)  (a 180 min)
  n=  2  media   -35%  mediana   -35%  descartado: score bajo  (a 180 min)
  n=  1  media   -97%  mediana   -97%  operado  (a 60 min)
  n=  1  media   -97%  mediana   -97%  operado  (a 180 min)
  n=  1  media    -3%  mediana    -3%  descartado: riesgo critico segun RugCheck  (a 60 min)
  sin datos de precio posterior: 3

DIAGNOSTICO
{"tokens_vistos": 16290, "evaluaciones": 10633, "con_volumen": 199, "rugcheck_llamadas": 199, "ws_reconexiones": 2, "sin_par": 29112}
known muestra: [["1KKdiQzrddyixvH86k6KoMLGYc3gXn3aqdkbHpjG2zE", {"name": "Orca Locker", "type": "LOCKER"}], ["26jzGHLAsTox1jbj1V97nbnRwAXyP8r7rbwtsDnmmyWL", {"name": "Meteora DLMM Pool", "type": "AMM"}], ["2GQdjFEbBk9mJMiwgi7ZhsSTph2TijjdcpdsPGtwoCAE", {"name": "Meteora DLMM Pool", "type": "AMM"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Mint Authority still enabled": "danger", "Permanent Control Enabled": "danger", "Freeze Authority still enabled": "danger", "Mutable metadata": "warn", "Low Liquidity": "danger", "Single holder ownership": "danger", "High holder concentration": "warn", "Top 10 holders high ownership": "danger", "Missing file metadata": "warn", "Fee config enabled": "warn", "Copycat token": "warn"}
rugcheck holder0: {"address": "9hCfLyQjxoCGS4ZcEyumscGTRwQtmD6keQ2kHWtxqXec", "amount": 1822169459720, "decimals": 8, "pct": 19.13437026911865, "uiAmount": 18221.6945972, "uiAmountString": "18221.6945972", "owner": "S7vYFFWH6BjJyEsdrPQpqpYTqLTrPRK6KW3VwsJuRaS", "insider": false}