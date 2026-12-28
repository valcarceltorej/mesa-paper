EJECUCION 20261228_0159

RESUMEN
Equity final: 989.56 (-1.0%)
Max drawdown: -1.0%
Pares vistos: 11615, pasan filtros: 3
Operaciones cerradas: 1, ganadoras: 0
Ganancia media: +0.0%, perdida media: -13.1%
Motivos de descarte:
  10267  volumen 1h < 50k$
   1305  sin par en DexScreener
     37  red de insiders detectada
     29  top 10 holders > 20%
     13  riesgo critico segun RugCheck
      9  mint no revocado
      2  LP no bloqueado
      1  freeze authority activo
      1  score 0.44 < 0.60
      1  score 0.36 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               5162
  evaluaciones con precio:     10310
  con volumen >= 50k$:         43
  pasan filtros de seguridad:  3
  aprobados por el Analyst:    1
  compras simuladas:           1

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 13  media   +32%  mediana    -1%  descartado: top 10 holders > 20%  (a 60 min)
  n=  5  media  +207%  mediana   -42%  descartado: top 10 holders > 20%  (a 180 min)
  n=  4  media    -4%  mediana    -1%  descartado: red de insiders detectada  (a 60 min)
  n=  4  media    -0%  mediana    -0%  descartado: mint no revocado  (a 60 min)
  n=  2  media    -3%  mediana    -3%  descartado: LP no bloqueado  (a 60 min)
  n=  2  media    +5%  mediana    +5%  descartado: LP no bloqueado  (a 180 min)
  n=  1  media   -99%  mediana   -99%  operado  (a 60 min)
  n=  1  media    -3%  mediana    -3%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n=  1  media   -99%  mediana   -99%  operado  (a 180 min)
  n=  1  media   -89%  mediana   -89%  descartado: red de insiders detectada  (a 180 min)
  n=  1  media    -7%  mediana    -7%  descartado: score bajo  (a 60 min)
  n=  1  media    -4%  mediana    -4%  descartado: riesgo critico segun RugCheck  (a 180 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 5162, "evaluaciones": 10310, "con_volumen": 43, "rugcheck_llamadas": 43, "sin_par": 1305, "ws_reconexiones": 1}
known muestra: [["24DCggdPaoQwhf6URbkP1Jfhi7ddX9rHSu2ZpPknx8Ua", {"name": "Meteora DAMM v2 Position", "type": "AMM"}], ["2SvMMdhPJ3QhnKqH2icCziy8ompzwDqQVpdTku9i8hdK", {"name": "Printr Stake Pool", "type": "LOCKER"}], ["2W4zacSXkjeZQ1U4qfwqNssqZuWj3T6Eyx8eAKynrPg6", {"name": "Meteora DAMM v2 Position", "type": "AMM"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Mint Authority still enabled": "danger", "Large Amount of LP Unlocked": "danger", "Top 10 holders high ownership": "danger", "Single holder ownership": "warn", "High ownership": "danger", "Low amount of LP Providers": "warn", "Mutable metadata": "warn", "Low Liquidity": "danger", "High market cap per holder": "warn", "Permanent Control Enabled": "danger", "Freeze Authority still enabled": "danger"}
rugcheck holder0: {"address": "7c3iepAJkw8MRF6Rm5LyxB1Vbkxgq4EAAkGy7LNQtFfV", "amount": 11714999163009, "decimals": 9, "pct": 29.43769690052349, "uiAmount": 11714.999163009, "uiAmountString": "11714.999163009", "owner": "BdJVbMKdJCYaV1ce1MYj79ZWvJPtX4A7vHzfdHLS3jmL", "insider": false}