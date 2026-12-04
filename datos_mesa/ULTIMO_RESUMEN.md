EJECUCION 20261203_2341

RESUMEN
Equity final: 966.41 (-3.4%)
Max drawdown: -3.4%
Pares vistos: 7668, pasan filtros: 5
Operaciones cerradas: 3, ganadoras: 0
Ganancia media: +0.0%, perdida media: -14.2%
Motivos de descarte:
   6563  volumen 1h < 50k$
   1023  sin par en DexScreener
     58  riesgo critico segun RugCheck
     57  red de insiders detectada
     47  top 10 holders > 20%
     34  mint no revocado
      2  LP no bloqueado
      2  sin datos de seguridad (no se opera)
      1  score 0.57 < 0.60
      1  score 0.51 < 0.60
      1  dev vinculado a rugs
      1  freeze authority activo

EMBUDO (de arriba abajo)
  tokens vistos:               3553
  evaluaciones con precio:     6645
  con volumen >= 50k$:         83
  pasan filtros de seguridad:  5
  aprobados por el Analyst:    3
  compras simuladas:           3

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 29  media    -1%  mediana    -1%  descartado: mint no revocado  (a 60 min)
  n= 21  media    -2%  mediana    -2%  descartado: mint no revocado  (a 180 min)
  n= 15  media   -10%  mediana    -2%  descartado: red de insiders detectada  (a 60 min)
  n= 12  media   -16%  mediana    -6%  descartado: top 10 holders > 20%  (a 60 min)
  n= 11  media    -4%  mediana    -3%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n= 10  media   -14%  mediana    -5%  descartado: top 10 holders > 20%  (a 180 min)
  n=  8  media    -7%  mediana    -4%  descartado: riesgo critico segun RugCheck  (a 180 min)
  n=  8  media   -25%  mediana    -3%  descartado: red de insiders detectada  (a 180 min)
  n=  3  media    -8%  mediana   -99%  operado  (a 60 min)
  n=  2  media  +116%  mediana  +116%  descartado: score bajo  (a 60 min)
  n=  2  media    -0%  mediana    -0%  descartado: sin datos de seguridad (no se opera)  (a 60 min)
  n=  1  media   -98%  mediana   -98%  descartado: score bajo  (a 180 min)
  n=  1  media  -100%  mediana  -100%  operado  (a 180 min)
  n=  1  media   -69%  mediana   -69%  descartado: volumen 1h < 50k$  (a 60 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 3553, "ws_reconexiones": 2, "evaluaciones": 6645, "con_volumen": 83, "rugcheck_llamadas": 83, "sin_par": 1023}
known muestra: [["5JpoLudUjUKiUPUE3pJLPFsWrU26zQgRbedX9Jxjg4sh", {"name": "Meteora DAMM v2 Pool", "type": "AMM"}], ["5q1p1ys9HPHHDrkkc6LzshiRsG9ijM6ifYTt4JxfZa9j", {"name": "Pump Fun AMM", "type": "AMM"}], ["7F7T6SaZU3Uu7mtd2DutXyoGkNbkNP6bB4u6XbxNKWPX", {"name": "Pump Fun", "type": "AMM"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Low Liquidity": "danger", "Mint Authority still enabled": "danger", "Single holder ownership": "danger", "High holder concentration": "warn", "Missing file metadata": "warn", "Mutable metadata": "warn", "Copycat token": "warn", "Large Amount of LP Unlocked": "danger", "Top 10 holders high ownership": "danger", "High holder correlation": "warn", "Permanent Control Enabled": "danger", "Freeze Authority still enabled": "danger", "Creator history of rugged tokens": "danger"}
rugcheck holder0: {"address": "CE7U9SWMKtuf5rHuPPbfWx1Dx1mx9a8K3qhH1tt3en7K", "amount": 170457943718704, "decimals": 6, "pct": 17.98244397893475, "uiAmount": 170446255.712304, "uiAmountString": "170457943.718704", "owner": "jh1u4Z8UQd9QyFhvAaWfKdLBZk2hTcKJ2MBnp992Uui", "insider": false}