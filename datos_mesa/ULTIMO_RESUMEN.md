EJECUCION 20261212_1147

RESUMEN
Equity final: 1061.06 (+6.1%)
Max drawdown: -1.8%
Pares vistos: 6587, pasan filtros: 5
Operaciones cerradas: 2, ganadoras: 2
Ganancia media: +37.7%, perdida media: +0.0%
Motivos de descarte:
   5530  volumen 1h < 50k$
   1007  sin par en DexScreener
     25  top 10 holders > 20%
     24  red de insiders detectada
     21  riesgo critico segun RugCheck
      7  sin datos de seguridad (no se opera)
      5  mint no revocado
      3  dev vinculado a rugs
      2  score 0.12 < 0.60
      1  score 0.45 < 0.60
      1  freeze authority activo

EMBUDO (de arriba abajo)
  tokens vistos:               3058
  evaluaciones con precio:     5580
  con volumen >= 50k$:         51
  pasan filtros de seguridad:  5
  aprobados por el Analyst:    2
  compras simuladas:           2

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 14  media   -35%  mediana   -50%  descartado: top 10 holders > 20%  (a 60 min)
  n=  7  media   -29%  mediana   -21%  descartado: red de insiders detectada  (a 60 min)
  n=  7  media   -70%  mediana   -75%  descartado: top 10 holders > 20%  (a 180 min)
  n=  7  media    -9%  mediana    -8%  descartado: sin datos de seguridad (no se opera)  (a 60 min)
  n=  4  media    -0%  mediana    -0%  descartado: mint no revocado  (a 60 min)
  n=  2  media   -98%  mediana   -98%  operado  (a 60 min)
  n=  1  media    -1%  mediana    -1%  descartado: score bajo  (a 60 min)
  n=  1  media    -8%  mediana    -8%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n=  1  media   -82%  mediana   -82%  descartado: volumen 1h < 50k$  (a 60 min)
  n=  1  media    -7%  mediana    -7%  descartado: score bajo  (a 180 min)
  n=  1  media   -98%  mediana   -98%  descartado: red de insiders detectada  (a 180 min)
  n=  1  media   -99%  mediana   -99%  operado  (a 180 min)
  n=  1  media   -10%  mediana   -10%  descartado: riesgo critico segun RugCheck  (a 180 min)
  n=  1  media   -86%  mediana   -86%  descartado: volumen 1h < 50k$  (a 180 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 3058, "evaluaciones": 5580, "sin_par": 1007, "con_volumen": 51, "rugcheck_llamadas": 51, "ws_reconexiones": 1}
known muestra: [["4WHtdp4LRKoBsmRz4uGoWnwU39sjWvFinieW4F4yNGbk", {"name": "Pump Fun", "type": "AMM"}], ["6RjjLgi4WRCPf1LgiWoe3QF82sPoW7zcW1WRe5iBNarF", {"name": "Creator", "type": "CREATOR"}], ["C5nrpTNmJxRVffRFHvv8c25hMQPU6iECq8zsHTuRhTug", {"name": "Printr Stake Pool", "type": "LOCKER"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Low Liquidity": "danger", "Creator history of rugged tokens": "danger", "Mint Authority still enabled": "danger", "Top 10 holders high ownership": "danger", "Single holder ownership": "danger", "Missing file metadata": "warn", "Mutable metadata": "warn", "Permanent Control Enabled": "danger", "Freeze Authority still enabled": "danger", "High market cap per holder": "warn", "High ownership": "danger"}
rugcheck holder0: {"address": "GXzWokvBXTkFqorZGKYmceXFi9syixQUX6pJRQMW2KG7", "amount": 941688363095516, "decimals": 6, "pct": 94.1688363095516, "uiAmount": 941688363.095516, "uiAmountString": "941688363.095516", "owner": "FMx4drFG88E3KX8GPnSVeSVnvFtcnFJJkN5fokRKwriv", "insider": false}