EJECUCION 20261218_0118

RESUMEN
Equity final: 1000.00 (+0.0%)
Max drawdown: 0.0%
Pares vistos: 11470, pasan filtros: 0
Operaciones cerradas: 0, ganadoras: 0
Ganancia media: +0.0%, perdida media: +0.0%
Motivos de descarte:
  10964  volumen 1h < 50k$
    469  sin par en DexScreener
     31  sin datos de seguridad (no se opera)
      4  mint no revocado
      4  top 10 holders > 20%
      4  riesgo critico segun RugCheck
      2  red de insiders detectada

EMBUDO (de arriba abajo)
  tokens vistos:               5051
  evaluaciones con precio:     11001
  con volumen >= 50k$:         38
  pasan filtros de seguridad:  0
  aprobados por el Analyst:    0
  compras simuladas:           0

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 24  media    +8%  mediana   -12%  descartado: sin datos de seguridad (no se opera)  (a 60 min)
  n= 13  media   -23%  mediana   -26%  descartado: sin datos de seguridad (no se opera)  (a 180 min)
  n=  1  media   +24%  mediana   +24%  descartado: volumen 1h < 50k$  (a 60 min)
  n=  1  media   +58%  mediana   +58%  descartado: volumen 1h < 50k$  (a 180 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 5051, "evaluaciones": 11001, "con_volumen": 38, "rugcheck_llamadas": 41, "sin_par": 469, "error_red": 1, "http_400": 2, "ws_reconexiones": 1}
known muestra: [["HYor1bvK8hXNVisZyhiwR8jdaL3tySU3euSnPLP9tRmV", {"name": "Printr Stake Pool", "type": "LOCKER"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Low Liquidity": "danger", "Mint Authority still enabled": "danger", "Single holder ownership": "danger", "High holder concentration": "warn", "Missing file metadata": "warn", "Mutable metadata": "warn", "Low amount of LP Providers": "warn"}
rugcheck holder0: null