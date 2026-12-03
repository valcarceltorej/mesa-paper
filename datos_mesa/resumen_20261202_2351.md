EJECUCION 20261202_2351

RESUMEN
Equity final: 1000.00 (+0.0%)
Max drawdown: 0.0%
Pares vistos: 6658, pasan filtros: 9
Operaciones cerradas: 0, ganadoras: 0
Ganancia media: +0.0%, perdida media: +0.0%
Motivos de descarte:
   6045  volumen 1h < 50k$
    506  sin par en DexScreener
     86  red de insiders detectada
     32  top 10 holders > 20%
     27  riesgo critico segun RugCheck
     21  mint no revocado
      7  freeze authority activo
      5  sin datos de seguridad (no se opera)
      2  score 0.43 < 0.60
      1  LP no bloqueado
      1  score 0.10 < 0.60
      1  score 0.20 < 0.60
      1  score 0.41 < 0.60
      1  score 0.14 < 0.60
      1  score 0.23 < 0.60
      1  score 0.46 < 0.60
      1  score 0.47 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               2667
  evaluaciones con precio:     6152
  con volumen >= 50k$:         107
  pasan filtros de seguridad:  9
  aprobados por el Analyst:    0
  compras simuladas:           0

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 42  media +10843%  mediana    +3%  descartado: red de insiders detectada  (a 60 min)
  n= 25  media +17073%  mediana    -3%  descartado: red de insiders detectada  (a 180 min)
  n= 19  media    -0%  mediana    +0%  descartado: mint no revocado  (a 60 min)
  n= 10  media    -0%  mediana    -0%  descartado: mint no revocado  (a 180 min)
  n=  9  media    -4%  mediana    -0%  descartado: score bajo  (a 60 min)
  n=  9  media  +101%  mediana   -15%  descartado: top 10 holders > 20%  (a 60 min)
  n=  6  media   -36%  mediana   -17%  descartado: score bajo  (a 180 min)
  n=  6  media   -29%  mediana   -16%  descartado: top 10 holders > 20%  (a 180 min)
  n=  4  media    +2%  mediana    +0%  descartado: sin datos de seguridad (no se opera)  (a 60 min)
  n=  2  media   -10%  mediana   -10%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n=  2  media    +3%  mediana    +3%  descartado: sin datos de seguridad (no se opera)  (a 180 min)
  n=  1  media   -17%  mediana   -17%  descartado: riesgo critico segun RugCheck  (a 180 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 2667, "evaluaciones": 6152, "con_volumen": 107, "rugcheck_llamadas": 107, "sin_par": 506, "ws_reconexiones": 3}
known muestra: [["3964uwZiEPB6Wu9uYoScj72LKBTGQgvXgzHVDyZrVg4E", {"name": "Pump Fun AMM", "type": "AMM"}], ["4oatEJ37jdzwWfNmLi19HUKrCoQ8Y1j2W21GRvdiThBh", {"name": "Printr Stake Pool", "type": "LOCKER"}], ["7ouYrUBoQtDhz5pX3zJbexScmh7QH86H47ZhqrcAVctS", {"name": "Pump Fun AMM", "type": "AMM"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Low Liquidity": "danger", "Mint Authority still enabled": "danger", "Permanent Control Enabled": "danger", "Freeze Authority still enabled": "danger", "Top 10 holders high ownership": "danger", "Single holder ownership": "warn", "High ownership": "danger", "Mutable metadata": "warn", "Copycat token": "warn", "High holder concentration": "warn", "Missing file metadata": "warn", "High holder correlation": "warn"}
rugcheck holder0: {"address": "5r65c3ACgajDRezXTohCu22CajARy2hu1iMZ8covqsvc", "amount": 6639155806430, "decimals": 0, "pct": 0.711848096794584, "uiAmount": 6639155806430, "uiAmountString": "6639155806430", "owner": "8DL5hf7FrQGT6dNcCJBu76fEPFh4CE3W75vXs2bmizHG", "insider": false}