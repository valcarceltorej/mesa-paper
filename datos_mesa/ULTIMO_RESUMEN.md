EJECUCION 20270101_0233

RESUMEN
Equity final: 1000.00 (+0.0%)
Max drawdown: 0.0%
Pares vistos: 9314, pasan filtros: 9
Operaciones cerradas: 0, ganadoras: 0
Ganancia media: +0.0%, perdida media: +0.0%
Motivos de descarte:
   8987  volumen 1h < 50k$
    282  sin par en DexScreener
     33  red de insiders detectada
     26  top 10 holders > 20%
     13  riesgo critico segun RugCheck
      4  mint no revocado
      3  score 0.41 < 0.60
      2  score 0.43 < 0.60
      2  dev vinculado a rugs
      2  score 0.16 < 0.60
      1  score 0.46 < 0.60
      1  score 0.42 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               3999
  evaluaciones con precio:     9032
  con volumen >= 50k$:         45
  pasan filtros de seguridad:  9
  aprobados por el Analyst:    0
  compras simuladas:           0

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n=  9  media    -1%  mediana    -2%  descartado: top 10 holders > 20%  (a 60 min)
  n=  9  media   -23%  mediana    -6%  descartado: score bajo  (a 60 min)
  n=  7  media   -13%  mediana    -3%  descartado: red de insiders detectada  (a 60 min)
  n=  5  media   -32%  mediana    -3%  descartado: score bajo  (a 180 min)
  n=  3  media    +0%  mediana    -0%  descartado: mint no revocado  (a 60 min)
  n=  3  media   -26%  mediana   -33%  descartado: red de insiders detectada  (a 180 min)
  n=  2  media   -42%  mediana   -42%  descartado: top 10 holders > 20%  (a 180 min)
  n=  2  media   -39%  mediana   -39%  descartado: dev vinculado a rugs  (a 60 min)
  n=  1  media    +1%  mediana    +1%  descartado: mint no revocado  (a 180 min)
  n=  1  media    -6%  mediana    -6%  descartado: dev vinculado a rugs  (a 180 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 3999, "evaluaciones": 9032, "con_volumen": 45, "rugcheck_llamadas": 45, "sin_par": 282, "ws_reconexiones": 1}
known muestra: [["3cG8ybaGHrheMWazMbuoCgzfinVQtVH56UV4GCBw3yTx", {"name": "Pump Fun", "type": "AMM"}], ["5qaVYVRG5cZ4zHjEUsLqJw8w7PK1pA3h5kNptif8S6jQ", {"name": "Printr Stake Pool", "type": "LOCKER"}], ["BSg3HVstHPtbtwhRjP4aJWE3gxpyfiFHHSPJDVDKiFM8", {"name": "Creator", "type": "CREATOR"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Mint Authority still enabled": "danger", "Mutable metadata": "warn", "Low Liquidity": "danger", "Creator history of rugged tokens": "danger", "Copycat token": "warn"}
rugcheck holder0: {"address": "8VzRLoj4RcSD856UbS3cB5NJJmn1iumqxdWepLVCm68b", "amount": 392970073172393, "decimals": 6, "pct": 39.2970073172393, "uiAmount": 392970073.172393, "uiAmountString": "392970073.172393", "owner": "3cG8ybaGHrheMWazMbuoCgzfinVQtVH56UV4GCBw3yTx", "insider": false}