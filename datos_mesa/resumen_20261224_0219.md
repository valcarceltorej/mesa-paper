EJECUCION 20261224_0219

RESUMEN
Equity final: 1000.00 (+0.0%)
Max drawdown: 0.0%
Pares vistos: 18493, pasan filtros: 8
Operaciones cerradas: 0, ganadoras: 0
Ganancia media: +0.0%, perdida media: +0.0%
Motivos de descarte:
  17739  volumen 1h < 50k$
    678  sin par en DexScreener
     53  red de insiders detectada
     49  top 10 holders > 20%
     37  riesgo critico segun RugCheck
     24  mint no revocado
      7  dev vinculado a rugs
      5  sin datos de seguridad (no se opera)
      2  score 0.27 < 0.60
      1  score 0.30 < 0.60
      1  score 0.45 < 0.60
      1  score 0.35 < 0.60
      1  score 0.33 < 0.60
      1  score 0.22 < 0.60
      1  score 0.23 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               7867
  evaluaciones con precio:     17815
  con volumen >= 50k$:         77
  pasan filtros de seguridad:  8
  aprobados por el Analyst:    0
  compras simuladas:           0

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 22  media    -4%  mediana    +1%  descartado: mint no revocado  (a 60 min)
  n= 18  media +37390%  mediana   -43%  descartado: top 10 holders > 20%  (a 60 min)
  n=  8  media   -38%  mediana   -19%  descartado: red de insiders detectada  (a 60 min)
  n=  8  media   -38%  mediana   -53%  descartado: top 10 holders > 20%  (a 180 min)
  n=  7  media    +2%  mediana    +2%  descartado: mint no revocado  (a 180 min)
  n=  4  media   -17%  mediana   -17%  descartado: dev vinculado a rugs  (a 60 min)
  n=  4  media    -7%  mediana    -4%  descartado: score bajo  (a 60 min)
  n=  4  media    +0%  mediana    +0%  descartado: sin datos de seguridad (no se opera)  (a 60 min)
  n=  3  media   -45%  mediana   -27%  descartado: red de insiders detectada  (a 180 min)
  n=  2  media   -34%  mediana   -34%  descartado: dev vinculado a rugs  (a 180 min)
  n=  1  media   -96%  mediana   -96%  descartado: volumen 1h < 50k$  (a 60 min)
  n=  1  media   -96%  mediana   -96%  descartado: volumen 1h < 50k$  (a 180 min)
  n=  1  media   -52%  mediana   -52%  descartado: score bajo  (a 180 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 7867, "evaluaciones": 17815, "con_volumen": 77, "rugcheck_llamadas": 77, "sin_par": 678, "ws_reconexiones": 1}
known muestra: [["5ZuV8eqkvzYFVEKbLvGBdexL2tFv7E5BCd2HZpjqbdg", {"name": "Creator", "type": "CREATOR"}], ["9gCtjTfRNLe8BmLha1mg4R7z1SAbeyMvovNVuhKmfT3F", {"name": "Pump Fun", "type": "AMM"}], ["BF11kB3UFDsoYQug6UoP2hciV4yXx2BD5GVeC9ynByFJ", {"name": "Printr Stake Pool", "type": "LOCKER"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Creator history of rugged tokens": "danger", "Mint Authority still enabled": "danger", "Low Liquidity": "danger", "Mutable metadata": "warn", "Low amount of LP Providers": "warn", "Permanent Control Enabled": "danger", "Freeze Authority still enabled": "danger"}
rugcheck holder0: {"address": "3ExpM8faCW8Esk1AmDjohKwgdsAQcncsiaRMgoqzFttC", "amount": 292410029490732, "decimals": 6, "pct": 29.24100294907332, "uiAmount": 292203801.164881, "uiAmountString": "292410029.490732", "owner": "F6U2AWjmjtKniLK8T9x9wNSWMJMWxhPquMbdD5cfaEuX", "insider": false}