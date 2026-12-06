EJECUCION 20261205_2242

RESUMEN
Equity final: 979.19 (-2.1%)
Max drawdown: -2.1%
Pares vistos: 5194, pasan filtros: 6
Operaciones cerradas: 1, ganadoras: 0
Ganancia media: +0.0%, perdida media: -26.0%
Motivos de descarte:
   4796  volumen 1h < 50k$
    361  sin par en DexScreener
     21  top 10 holders > 20%
     21  riesgo critico segun RugCheck
     20  red de insiders detectada
      8  mint no revocado
      5  dev vinculado a rugs
      5  LP no bloqueado
      3  freeze authority activo
      1  score 0.55 < 0.60
      1  score 0.15 < 0.60
      1  score 0.26 < 0.60
      1  score 0.43 < 0.60
      1  score 0.33 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               2241
  evaluaciones con precio:     4833
  con volumen >= 50k$:         37
  pasan filtros de seguridad:  6
  aprobados por el Analyst:    1
  compras simuladas:           1

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n=  9  media   -34%  mediana   -40%  descartado: top 10 holders > 20%  (a 60 min)
  n=  7  media    -3%  mediana    +0%  descartado: mint no revocado  (a 60 min)
  n=  7  media   -32%  mediana   -51%  descartado: top 10 holders > 20%  (a 180 min)
  n=  4  media   -21%  mediana    -5%  descartado: red de insiders detectada  (a 60 min)
  n=  3  media    +1%  mediana    +1%  descartado: mint no revocado  (a 180 min)
  n=  3  media    -4%  mediana    -6%  descartado: red de insiders detectada  (a 180 min)
  n=  3  media   -61%  mediana   -76%  descartado: score bajo  (a 60 min)
  n=  2  media   -46%  mediana   -46%  descartado: dev vinculado a rugs  (a 60 min)
  n=  1  media   -99%  mediana   -99%  operado  (a 60 min)
  n=  1  media   -80%  mediana   -80%  descartado: dev vinculado a rugs  (a 180 min)
  n=  1  media   +28%  mediana   +28%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n=  1  media   -99%  mediana   -99%  operado  (a 180 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 2241, "evaluaciones": 4833, "con_volumen": 37, "rugcheck_llamadas": 37, "ws_reconexiones": 8, "sin_par": 361}
known muestra: [["7kWsUH4UtBcBhAvip7a2RqqWz5taXY28B5ZD6vwD9tn9", {"name": "Pump Fun", "type": "AMM"}], ["C9NgnnGDd9runyjgYr232uhXkyyvZzUbYf8TYH6xd7Cn", {"name": "Creator", "type": "CREATOR"}], ["Ck3s4sveJbCD8F6Rnnwq33FqPAwNvXBWq7qnnAj89mMV", {"name": "Pump Fun", "type": "AMM"}]]
websocket: [Errno 111] Connect call failed ('216.155.134.164', 443)
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Creator history of rugged tokens": "danger", "Low Liquidity": "danger", "Mint Authority still enabled": "danger", "Freeze Authority still enabled": "danger", "Single holder ownership": "warn", "Mutable metadata": "warn", "Permanent Control Enabled": "danger", "Large Amount of LP Unlocked": "danger", "High holder concentration": "warn", "Missing file metadata": "warn"}
rugcheck holder0: {"address": "R43y6x4ebCpKwY1gpJqXFKwbKuwkoXNaLpWFh9wFMAy", "amount": 640200901162428, "decimals": 6, "pct": 64.0200901162428, "uiAmount": 630994796.737928, "uiAmountString": "640200901.162428", "owner": "7kWsUH4UtBcBhAvip7a2RqqWz5taXY28B5ZD6vwD9tn9", "insider": false}