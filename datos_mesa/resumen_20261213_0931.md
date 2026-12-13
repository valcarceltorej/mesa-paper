EJECUCION 20261213_0931

RESUMEN
Equity final: 994.64 (-0.5%)
Max drawdown: -2.3%
Pares vistos: 5596, pasan filtros: 4
Operaciones cerradas: 1, ganadoras: 0
Ganancia media: +0.0%, perdida media: -6.7%
Motivos de descarte:
   4439  volumen 1h < 50k$
   1120  sin par en DexScreener
     16  red de insiders detectada
     12  sin datos de seguridad (no se opera)
     11  top 10 holders > 20%
      5  riesgo critico segun RugCheck
      1  mint no revocado
      1  score 0.09 < 0.60
      1  ya operado (no promediar a la baja)
      1  score 0.10 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               2627
  evaluaciones con precio:     4476
  con volumen >= 50k$:         38
  pasan filtros de seguridad:  4
  aprobados por el Analyst:    2
  compras simuladas:           1

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n=  9  media   -24%  mediana   -71%  descartado: top 10 holders > 20%  (a 60 min)
  n=  6  media    +9%  mediana    -0%  descartado: sin datos de seguridad (no se opera)  (a 60 min)
  n=  4  media   -14%  mediana   -14%  descartado: red de insiders detectada  (a 60 min)
  n=  4  media   -26%  mediana   -32%  descartado: top 10 holders > 20%  (a 180 min)
  n=  3  media    -9%  mediana   -12%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n=  2  media    -6%  mediana    -6%  descartado: red de insiders detectada  (a 180 min)
  n=  1  media    -0%  mediana    -0%  descartado: mint no revocado  (a 60 min)
  n=  1  media   -21%  mediana   -21%  descartado: score bajo  (a 60 min)
  n=  1  media   -98%  mediana   -98%  operado  (a 60 min)
  n=  1  media   -98%  mediana   -98%  rechazado por Executor  (a 60 min)
  n=  1  media    +1%  mediana    +1%  descartado: mint no revocado  (a 180 min)
  n=  1  media   -25%  mediana   -25%  descartado: score bajo  (a 180 min)
  n=  1  media    -0%  mediana    -0%  descartado: volumen 1h < 50k$  (a 60 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 2627, "evaluaciones": 4476, "con_volumen": 38, "rugcheck_llamadas": 79, "sin_par": 1120, "ws_reconexiones": 1, "http_400": 29, "error_red": 25}
known muestra: [["C8k5xu1XpNMXCsNeLYpwVDTVTtHMZgWfA13pJcadesP7", {"name": "Pump Fun AMM", "type": "AMM"}], ["CECSbudirwFuapGdQWCkSWrgK9mbSVyh4RpPgBcr9oV4", {"name": "Pump Fun", "type": "AMM"}], ["EoNJ4j3UQ145q6iB5u3BU9AzmeqpvHWRKbBu17vvdJLd", {"name": "Pump Fun AMM", "type": "AMM"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Low Liquidity": "warn", "Mint Authority still enabled": "danger", "Mutable metadata": "warn", "Low amount of LP Providers": "warn"}
rugcheck holder0: {"address": "BWAZTAnhs2oKC9AD1Vo2z3F8XZG5xyxEtQb7FuntaTDN", "amount": 330688622198050, "decimals": 6, "pct": 35.09106075987436, "uiAmount": 330688622.19805, "uiAmountString": "330688622.19805", "owner": "FueecEHhUj3Dpy82hxPUrpgU2Sz53yYPXbXcnWTPNgFk", "insider": false}