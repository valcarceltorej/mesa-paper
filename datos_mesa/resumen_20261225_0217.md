EJECUCION 20261225_0217

RESUMEN
Equity final: 1000.00 (+0.0%)
Max drawdown: 0.0%
Pares vistos: 12715, pasan filtros: 5
Operaciones cerradas: 0, ganadoras: 0
Ganancia media: +0.0%, perdida media: +0.0%
Motivos de descarte:
  12342  volumen 1h < 50k$
    275  sin par en DexScreener
     75  red de insiders detectada
     55  top 10 holders > 20%
     22  riesgo critico segun RugCheck
      7  mint no revocado
      3  dev vinculado a rugs
      1  score 0.31 < 0.60
      1  score 0.44 < 0.60
      1  score 0.11 < 0.60
      1  score 0.12 < 0.60
      1  score 0.34 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               5649
  evaluaciones con precio:     12440
  con volumen >= 50k$:         99
  pasan filtros de seguridad:  5
  aprobados por el Analyst:    0
  compras simuladas:           0

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 33  media   -11%  mediana   -44%  descartado: top 10 holders > 20%  (a 60 min)
  n= 19  media   -16%  mediana    -4%  descartado: red de insiders detectada  (a 60 min)
  n= 10  media   -23%  mediana   -22%  descartado: red de insiders detectada  (a 180 min)
  n=  8  media  +311%  mediana   -61%  descartado: top 10 holders > 20%  (a 180 min)
  n=  5  media    +0%  mediana    +0%  descartado: mint no revocado  (a 60 min)
  n=  4  media    -4%  mediana    -4%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n=  3  media   +28%  mediana    -1%  descartado: score bajo  (a 60 min)
  n=  2  media    -7%  mediana    -7%  descartado: score bajo  (a 180 min)
  n=  1  media    -0%  mediana    -0%  descartado: mint no revocado  (a 180 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 5649, "evaluaciones": 12440, "con_volumen": 99, "rugcheck_llamadas": 99, "sin_par": 275, "ws_reconexiones": 1}
known muestra: [["55iyB7woi2SNtq99Ni7fj4SXQk7ycjiNv3pUip9UihwZ", {"name": "Pump Fun AMM", "type": "AMM"}], ["55m5ZQBA7zwyq6YN9fYBT92rKYVhTYThigbshR8P6RNn", {"name": "Pump Fun AMM", "type": "AMM"}], ["95FVfofVah3CeWjdURWxYtrdy3egwtRsi7QxW2CGWw5S", {"name": "Pump Fun AMM", "type": "AMM"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Low amount of LP Providers": "warn", "Low Liquidity": "warn", "Mint Authority still enabled": "danger", "Mutable metadata": "warn", "Copycat token": "warn", "Creator history of rugged tokens": "danger"}
rugcheck holder0: {"address": "6dJaqzk73p1ef1UePySk9FLASXwes5cABT65KWxBkREq", "amount": 526003135681419, "decimals": 6, "pct": 54.65433952018051, "uiAmount": 526105484.280403, "uiAmountString": "526003135.681419", "owner": "EVNzSyAdnohQ4fmnPW1xSGig5r1TCF9LygJ3qcJQMf5h", "insider": false}