EJECUCION 20261129_2243

RESUMEN
Equity final: 997.88 (-0.2%)
Max drawdown: -0.4%
Pares vistos: 4349, pasan filtros: 6
Operaciones cerradas: 0, ganadoras: 0
Ganancia media: +0.0%, perdida media: +0.0%
Motivos de descarte:
   4039  volumen 1h < 50k$
    270  sin par en DexScreener
     28  sin datos de seguridad (no se opera)
      5  riesgo critico segun RugCheck
      3  top 10 holders > 20%
      1  score 0.36 < 0.60
      1  score 0.35 < 0.60
      1  score 0.44 < 0.60
      1  score 0.50 < 0.60
      1  score 0.46 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               1943
  evaluaciones con precio:     4079
  con volumen >= 50k$:         41
  pasan filtros de seguridad:  6
  aprobados por el Analyst:    1
  compras simuladas:           1

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 21  media   -20%  mediana    -8%  descartado: sin datos de seguridad (no se opera)  (a 60 min)
  n=  8  media   -19%  mediana    -7%  descartado: sin datos de seguridad (no se opera)  (a 180 min)
  n=  4  media    -8%  mediana    -6%  descartado: score bajo  (a 60 min)
  n=  4  media    -2%  mediana    -5%  descartado: score bajo  (a 180 min)
  n=  3  media    -0%  mediana    +1%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n=  3  media   +85%  mediana    +6%  descartado: top 10 holders > 20%  (a 60 min)
  n=  3  media    -0%  mediana    +1%  descartado: riesgo critico segun RugCheck  (a 180 min)
  n=  3  media    +5%  mediana    -9%  descartado: top 10 holders > 20%  (a 180 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 1943, "evaluaciones": 4079, "con_volumen": 41, "error_red": 4, "rugcheck_llamadas": 138, "http_400": 10, "sin_par": 270, "ws_reconexiones": 1, "http_502": 112}
known muestra: [["566g1FQPdyZy3U8eRAyqh3z3m7VbFrPU62rzk7xNfrJP", {"name": "Pump Fun", "type": "AMM"}], ["7sS3TV5ZBxCh2pihQv96zts7WBXRT4e7t59vmRivdYNL", {"name": "Pump Fun AMM", "type": "AMM"}], ["AE8RfLFpewgAqUj1tuXopwsaVGrBqeL22oGwHjhBGpMA", {"name": "Creator", "type": "CREATOR"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Low Liquidity": "danger"}
rugcheck holder0: {"address": "3LRS6gWdwpwcksB6znsezTCM2csgZZiuKssFAVozJu8M", "amount": 913530895570878, "decimals": 6, "pct": 99.73050334742048, "uiAmount": 913530895.570878, "uiAmountString": "913530895.570878", "owner": "Ci6VQWrdtGYU3MxEVVguqnZZ2QguddJnmJUDoAgNAEuE", "insider": false}