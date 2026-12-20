EJECUCION 20261220_0037

RESUMEN
Equity final: 983.32 (-1.7%)
Max drawdown: -1.7%
Pares vistos: 10491, pasan filtros: 9
Operaciones cerradas: 1, ganadoras: 0
Ganancia media: +0.0%, perdida media: -20.9%
Motivos de descarte:
  10012  volumen 1h < 50k$
    444  sin par en DexScreener
     23  red de insiders detectada
     12  top 10 holders > 20%
      7  riesgo critico segun RugCheck
      2  score 0.19 < 0.60
      2  score 0.35 < 0.60
      1  score 0.23 < 0.60
      1  score 0.37 < 0.60
      1  score 0.36 < 0.60
      1  score 0.43 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               4593
  evaluaciones con precio:     10047
  con volumen >= 50k$:         35
  pasan filtros de seguridad:  9
  aprobados por el Analyst:    1
  compras simuladas:           1

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 14  media    -7%  mediana    +1%  descartado: red de insiders detectada  (a 60 min)
  n= 11  media    -1%  mediana    -3%  descartado: red de insiders detectada  (a 180 min)
  n=  7  media   -38%  mediana   -44%  descartado: top 10 holders > 20%  (a 60 min)
  n=  5  media   +80%  mediana   -21%  descartado: score bajo  (a 60 min)
  n=  3  media   -42%  mediana   -41%  descartado: top 10 holders > 20%  (a 180 min)
  n=  1  media  -100%  mediana  -100%  operado  (a 60 min)
  n=  1  media  -100%  mediana  -100%  operado  (a 180 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 4593, "evaluaciones": 10047, "con_volumen": 35, "rugcheck_llamadas": 35, "sin_par": 444, "ws_reconexiones": 1}
known muestra: [["2R1eeUfG1ZdxDQmKrjE3woKcKJgZwgd1MVdCFP9iJody", {"name": "Pump Fun", "type": "AMM"}], ["7yu1H3URegJKmNF1uRjiBcvNDcibw9D9CQsZRcXhdGtf", {"name": "Pump Fun AMM", "type": "AMM"}], ["81B1yD52EQK8rovDDJ2jbpfCC8MH2Enmostgi7KZqjZX", {"name": "Pump Fun AMM", "type": "AMM"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Low amount of LP Providers": "warn", "Low Liquidity": "danger"}
rugcheck holder0: {"address": "7NocGbqA38yUpD8je1c37CiUX6Py4yPaPHmEyL6SMcgb", "amount": 526629550721667, "decimals": 6, "pct": 54.71420362949257, "uiAmount": 525960258.12236, "uiAmountString": "526629550.721667", "owner": "81B1yD52EQK8rovDDJ2jbpfCC8MH2Enmostgi7KZqjZX", "insider": false}