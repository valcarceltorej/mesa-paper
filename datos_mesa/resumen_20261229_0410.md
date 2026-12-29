EJECUCION 20261229_0410

RESUMEN
Equity final: 988.41 (-1.2%)
Max drawdown: -1.2%
Pares vistos: 10188, pasan filtros: 5
Operaciones cerradas: 1, ganadoras: 0
Ganancia media: +0.0%, perdida media: -14.5%
Motivos de descarte:
   9111  volumen 1h < 50k$
   1022  sin par en DexScreener
     45  red de insiders detectada
     31  top 10 holders > 20%
     25  riesgo critico segun RugCheck
     14  mint no revocado
      4  LP no bloqueado
      1  score 0.15 < 0.60
      1  score 0.23 < 0.60
      1  score 0.42 < 0.60
      1  dev vinculado a rugs
      1  score 0.28 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               4503
  evaluaciones con precio:     9166
  con volumen >= 50k$:         56
  pasan filtros de seguridad:  5
  aprobados por el Analyst:    1
  compras simuladas:           1

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 14  media    +0%  mediana    +0%  descartado: mint no revocado  (a 60 min)
  n= 10  media   +10%  mediana    +1%  descartado: red de insiders detectada  (a 60 min)
  n=  9  media   -27%  mediana   -25%  descartado: top 10 holders > 20%  (a 60 min)
  n=  8  media    -0%  mediana    -0%  descartado: mint no revocado  (a 180 min)
  n=  6  media   +36%  mediana    -0%  descartado: red de insiders detectada  (a 180 min)
  n=  3  media  +112%  mediana   +33%  descartado: score bajo  (a 60 min)
  n=  3  media   +11%  mediana    +9%  descartado: score bajo  (a 180 min)
  n=  2  media   -40%  mediana   -40%  descartado: top 10 holders > 20%  (a 180 min)
  n=  1  media   -98%  mediana   -98%  operado  (a 60 min)
  n=  1  media   -98%  mediana   -98%  operado  (a 180 min)
  n=  1  media   +28%  mediana   +28%  descartado: volumen 1h < 50k$  (a 60 min)
  n=  1  media    +0%  mediana    +0%  descartado: LP no bloqueado  (a 60 min)
  n=  1  media    -2%  mediana    -2%  descartado: riesgo critico segun RugCheck  (a 60 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 4503, "evaluaciones": 9166, "con_volumen": 56, "rugcheck_llamadas": 56, "ws_reconexiones": 1, "sin_par": 1022}
known muestra: [["59a7FrKiUc2AEZwYj9QK1EZ6uvMQWMcEgfg6VvTaBsUc", {"name": "Pump Fun AMM", "type": "AMM"}], ["9mLv13okibhRLouKBuX9g9wEHh3Q6ArVUDzmNs6ErFmk", {"name": "Pump Fun", "type": "AMM"}], ["9qBP9kz412KrpiD1Fdxw7ectu95XmpWxuNUujQS3v6qn", {"name": "Pump Fun AMM", "type": "AMM"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Low Liquidity": "danger", "Mint Authority still enabled": "danger", "Permanent Control Enabled": "danger", "Freeze Authority still enabled": "danger", "Top 10 holders high ownership": "danger", "Single holder ownership": "warn", "Mutable metadata": "warn", "Low amount of LP Providers": "warn", "Large Amount of LP Unlocked": "danger", "High ownership": "danger", "Creator history of rugged tokens": "danger"}
rugcheck holder0: {"address": "DJjAJXs7qLnqCbL1gjRV9p9GkRz4hSVJZJmv2HVhd2Bd", "amount": 862693668521881, "decimals": 6, "pct": 87.95828848588773, "uiAmount": 862693668.521881, "uiAmountString": "862693668.521881", "owner": "59a7FrKiUc2AEZwYj9QK1EZ6uvMQWMcEgfg6VvTaBsUc", "insider": false}