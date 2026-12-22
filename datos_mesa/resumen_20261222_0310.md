EJECUCION 20261222_0310

RESUMEN
Equity final: 1000.00 (+0.0%)
Max drawdown: 0.0%
Pares vistos: 8205, pasan filtros: 1
Operaciones cerradas: 0, ganadoras: 0
Ganancia media: +0.0%, perdida media: +0.0%
Motivos de descarte:
   7805  volumen 1h < 50k$
    356  sin par en DexScreener
     26  red de insiders detectada
     20  top 10 holders > 20%
      5  sin datos de seguridad (no se opera)
      4  riesgo critico segun RugCheck
      1  score 0.42 < 0.60
      1  mint no revocado

EMBUDO (de arriba abajo)
  tokens vistos:               3692
  evaluaciones con precio:     7849
  con volumen >= 50k$:         44
  pasan filtros de seguridad:  1
  aprobados por el Analyst:    0
  compras simuladas:           0

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 19  media   -16%  mediana   -13%  descartado: top 10 holders > 20%  (a 60 min)
  n= 16  media   -14%  mediana    +3%  descartado: red de insiders detectada  (a 60 min)
  n=  8  media   -40%  mediana   -50%  descartado: red de insiders detectada  (a 180 min)
  n=  7  media   -53%  mediana   -48%  descartado: top 10 holders > 20%  (a 180 min)
  n=  4  media    +0%  mediana    +0%  descartado: sin datos de seguridad (no se opera)  (a 60 min)
  n=  2  media    +0%  mediana    +0%  descartado: sin datos de seguridad (no se opera)  (a 180 min)
  n=  1  media    -3%  mediana    -3%  descartado: score bajo  (a 60 min)
  n=  1  media    -3%  mediana    -3%  descartado: score bajo  (a 180 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 3692, "evaluaciones": 7849, "con_volumen": 44, "rugcheck_llamadas": 44, "sin_par": 356, "ws_reconexiones": 1}
known muestra: [["36jLHLwjTWWEmqj5pFuXpBnYX22351bU6JniJDv7LZ54", {"name": "Pump Fun", "type": "AMM"}], ["45qCD1vbvrLa1b7B8vVcqFMZRfGPJykgJPFRDXdEecR5", {"name": "Pump Fun", "type": "AMM"}], ["FAZsc7VaZeKPMvWRqkrd2ma2dQNZN5wZwomgmYky9G7B", {"name": "Printr Stake Pool", "type": "LOCKER"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Mint Authority still enabled": "danger", "Permanent Control Enabled": "danger", "Freeze Authority still enabled": "danger", "Low Liquidity": "danger", "Mutable metadata": "warn", "Low amount of LP Providers": "warn", "Copycat token": "warn", "Single holder ownership": "danger", "High holder concentration": "warn"}
rugcheck holder0: {"address": "3oY943WReXFtqhHPDekcYqc7MrD17u618CxxNRdNm2RX", "amount": 746427155956292, "decimals": 6, "pct": 74.6427155956292, "uiAmount": 746427155.956292, "uiAmountString": "746427155.956292", "owner": "36jLHLwjTWWEmqj5pFuXpBnYX22351bU6JniJDv7LZ54", "insider": false}