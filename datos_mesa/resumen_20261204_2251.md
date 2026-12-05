EJECUCION 20261204_2251

RESUMEN
Equity final: 975.25 (-2.5%)
Max drawdown: -2.5%
Pares vistos: 7210, pasan filtros: 10
Operaciones cerradas: 2, ganadoras: 0
Ganancia media: +0.0%, perdida media: -15.6%
Motivos de descarte:
   6748  volumen 1h < 50k$
    400  sin par en DexScreener
     38  red de insiders detectada
     35  top 10 holders > 20%
     31  riesgo critico segun RugCheck
     18  mint no revocado
     15  freeze authority activo
      4  sin datos de seguridad (no se opera)
      4  dev vinculado a rugs
      1  score 0.60 < 0.60
      1  score 0.14 < 0.60
      1  score 0.44 < 0.60
      1  enfriamiento tras stop (sin venganza)
      1  score 0.26 < 0.60
      1  score 0.52 < 0.60
      1  score 0.17 < 0.60
      1  score 0.50 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               2799
  evaluaciones con precio:     6810
  con volumen >= 50k$:         62
  pasan filtros de seguridad:  10
  aprobados por el Analyst:    3
  compras simuladas:           2

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 15  media   -13%  mediana    -0%  descartado: mint no revocado  (a 60 min)
  n= 13  media   -22%  mediana   -44%  descartado: top 10 holders > 20%  (a 60 min)
  n=  9  media   -46%  mediana   -41%  descartado: top 10 holders > 20%  (a 180 min)
  n=  6  media   -43%  mediana   -31%  descartado: red de insiders detectada  (a 60 min)
  n=  6  media   -17%  mediana    -0%  descartado: mint no revocado  (a 180 min)
  n=  5  media   -58%  mediana   -75%  descartado: score bajo  (a 60 min)
  n=  4  media   -48%  mediana   -47%  descartado: red de insiders detectada  (a 180 min)
  n=  3  media    -0%  mediana    -0%  descartado: sin datos de seguridad (no se opera)  (a 60 min)
  n=  3  media   -59%  mediana   -79%  descartado: score bajo  (a 180 min)
  n=  2  media   -98%  mediana   -98%  operado  (a 60 min)
  n=  2  media    -0%  mediana    -0%  descartado: sin datos de seguridad (no se opera)  (a 180 min)
  n=  2  media   -98%  mediana   -98%  operado  (a 180 min)
  n=  2  media   -23%  mediana   -23%  descartado: dev vinculado a rugs  (a 60 min)
  n=  1  media  +105%  mediana  +105%  rechazado por Executor  (a 60 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 2799, "evaluaciones": 6810, "con_volumen": 62, "rugcheck_llamadas": 62, "sin_par": 400, "ws_reconexiones": 3}
known muestra: [["14As9JF1Pr19y3dqFdwtk6dCKDxsTBJ6bPLWDBZVzkjV", {"name": "Meteora DLMM Pool", "type": "AMM"}], ["22ghsvZ3euN6CzvJveVvVyV1BrVovHC5gExwapaPncAq", {"name": "Meteora DLMM Pool", "type": "AMM"}], ["26UY4D6pBHgxYdPWuBP3sfyc4jJf6qQjPDxCJPhtUx3H", {"name": "Orca AMM", "type": "AMM"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Mint Authority still enabled": "danger", "Permanent Control Enabled": "danger", "Freeze Authority still enabled": "danger", "Single holder ownership": "warn", "High holder concentration": "warn", "Mutable metadata": "warn", "High holder correlation": "warn", "Low Liquidity": "danger", "Creator history of rugged tokens": "danger", "Top 10 holders high ownership": "danger", "High ownership": "danger", "Fee config enabled": "warn", "Missing file metadata": "warn", "Large Amount of LP Unlocked": "danger"}
rugcheck holder0: {"address": "PWtcxENygdrM877CZRBLUG7Gn4paNNFq58DwmUdms9b", "amount": 8461381169098, "decimals": 8, "pct": 36.847460052208355, "uiAmount": 84613.81169098, "uiAmountString": "84613.81169098", "owner": "S7vYFFWH6BjJyEsdrPQpqpYTqLTrPRK6KW3VwsJuRaS", "insider": false}