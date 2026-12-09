EJECUCION 20261208_2255

RESUMEN
Equity final: 1014.98 (+1.5%)
Max drawdown: -2.4%
Pares vistos: 7818, pasan filtros: 15
Operaciones cerradas: 2, ganadoras: 2
Ganancia media: +11.0%, perdida media: +0.0%
Motivos de descarte:
   6049  volumen 1h < 50k$
   1703  sin par en DexScreener
     36  red de insiders detectada
     35  top 10 holders > 20%
     31  riesgo critico segun RugCheck
     20  mint no revocado
      4  dev vinculado a rugs
      3  freeze authority activo
      2  score 0.46 < 0.60
      2  score 0.47 < 0.60
      1  score 0.39 < 0.60
      1  score 0.30 < 0.60
      1  score 0.35 < 0.60
      1  score 0.38 < 0.60
      1  score 0.43 < 0.60
      1  score 0.48 < 0.60
      1  score 0.13 < 0.60
      1  score 0.34 < 0.60
      1  LP no bloqueado

EMBUDO (de arriba abajo)
  tokens vistos:               3054
  evaluaciones con precio:     6115
  con volumen >= 50k$:         66
  pasan filtros de seguridad:  15
  aprobados por el Analyst:    3
  compras simuladas:           3

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 18  media    -0%  mediana    -0%  descartado: mint no revocado  (a 60 min)
  n= 15  media    -5%  mediana   -24%  descartado: top 10 holders > 20%  (a 60 min)
  n= 12  media    -1%  mediana    -0%  descartado: mint no revocado  (a 180 min)
  n= 10  media    +8%  mediana    -1%  descartado: score bajo  (a 60 min)
  n=  8  media    -5%  mediana   -51%  descartado: top 10 holders > 20%  (a 180 min)
  n=  7  media   -15%  mediana   -26%  descartado: red de insiders detectada  (a 60 min)
  n=  3  media   -58%  mediana   -83%  operado  (a 60 min)
  n=  3  media   -11%  mediana    -6%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n=  3  media   -59%  mediana   -78%  operado  (a 180 min)
  n=  3  media   -53%  mediana   -77%  descartado: red de insiders detectada  (a 180 min)
  n=  2  media    -3%  mediana    -3%  descartado: dev vinculado a rugs  (a 60 min)
  n=  2  media   -21%  mediana   -21%  descartado: score bajo  (a 180 min)
  n=  1  media   -16%  mediana   -16%  descartado: dev vinculado a rugs  (a 180 min)
  n=  1  media   -31%  mediana   -31%  descartado: riesgo critico segun RugCheck  (a 180 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 3054, "evaluaciones": 6115, "con_volumen": 66, "rugcheck_llamadas": 66, "sin_par": 1703, "ws_reconexiones": 1, "error_red": 1}
known muestra: [["45k89cKtFGthr4rNhwnw96KNM65NmbNemN67zVf5d5n7", {"name": "Printr Stake Pool", "type": "LOCKER"}], ["49hvj7gEwLdmyvn39MN2HG4ZaJiN3j8nSwtWM1T82JoT", {"name": "Creator", "type": "CREATOR"}], ["EiJA9w5JwLhj9eXNcrkRvsSmaGuF5zCvDWp5BzQBNuT8", {"name": "Pump Fun", "type": "AMM"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Mint Authority still enabled": "danger", "Single holder ownership": "danger", "High holder concentration": "warn", "Missing file metadata": "warn", "Mutable metadata": "warn", "Creator history of rugged tokens": "danger", "Permanent Control Enabled": "danger", "Freeze Authority still enabled": "danger", "Copycat token": "warn", "Low Liquidity": "danger", "Top 10 holders high ownership": "danger", "Large Amount of LP Unlocked": "danger", "Low amount of LP Providers": "warn"}
rugcheck holder0: {"address": "p35tNzEmsYmE5wsfbPdjDpmfcfLkNMCGej2Ug9vNn9H", "amount": 889710489151518, "decimals": 6, "pct": 88.9710898783933, "uiAmount": 889710489.151518, "uiAmountString": "889710489.151518", "owner": "Gt4RtxHaA9WWdgDJiXG8xgfE4p4p5pWNTFzucHMUQ9TW", "insider": false}