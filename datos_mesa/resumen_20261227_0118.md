EJECUCION 20261227_0118

RESUMEN
Equity final: 973.92 (-2.6%)
Max drawdown: -2.6%
Pares vistos: 13703, pasan filtros: 23
Operaciones cerradas: 1, ganadoras: 0
Ganancia media: +0.0%, perdida media: -32.6%
Motivos de descarte:
  12454  volumen 1h < 50k$
   1062  sin par en DexScreener
    122  red de insiders detectada
     87  top 10 holders > 20%
     50  riesgo critico segun RugCheck
      7  dev vinculado a rugs
      3  score 0.26 < 0.60
      3  mint no revocado
      3  sin datos de seguridad (no se opera)
      2  score 0.35 < 0.60
      2  score 0.42 < 0.60
      2  score 0.38 < 0.60
      2  score 0.12 < 0.60
      2  score 0.24 < 0.60
      2  score 0.20 < 0.60
      1  score 0.14 < 0.60
      1  LP no bloqueado
      1  score 0.58 < 0.60
      1  score 0.29 < 0.60
      1  score 0.33 < 0.60
      1  score 0.41 < 0.60
      1  score 0.30 < 0.60
      1  score 0.49 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               5896
  evaluaciones con precio:     12641
  con volumen >= 50k$:         189
  pasan filtros de seguridad:  23
  aprobados por el Analyst:    1
  compras simuladas:           1

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 77  media   -37%  mediana   -41%  descartado: top 10 holders > 20%  (a 60 min)
  n= 47  media   -38%  mediana   -48%  descartado: top 10 holders > 20%  (a 180 min)
  n= 36  media    -9%  mediana    -0%  descartado: red de insiders detectada  (a 60 min)
  n= 22  media   -18%  mediana    -8%  descartado: score bajo  (a 60 min)
  n= 14  media   -16%  mediana    -4%  descartado: red de insiders detectada  (a 180 min)
  n= 14  media   -17%  mediana    -9%  descartado: score bajo  (a 180 min)
  n= 11  media   -16%  mediana    -3%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n=  7  media   -30%  mediana   -18%  descartado: dev vinculado a rugs  (a 60 min)
  n=  5  media   -42%  mediana   -20%  descartado: dev vinculado a rugs  (a 180 min)
  n=  3  media    +0%  mediana    +0%  descartado: mint no revocado  (a 60 min)
  n=  3  media   -67%  mediana  -100%  descartado: sin datos de seguridad (no se opera)  (a 60 min)
  n=  3  media    +5%  mediana    +8%  descartado: riesgo critico segun RugCheck  (a 180 min)
  n=  2  media   -49%  mediana   -49%  descartado: mint no revocado  (a 180 min)
  n=  2  media  -100%  mediana  -100%  descartado: sin datos de seguridad (no se opera)  (a 180 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 5896, "evaluaciones": 12641, "con_volumen": 189, "rugcheck_llamadas": 189, "sin_par": 1062, "ws_reconexiones": 1}
known muestra: [["33vHbRyszCxWRUYjP1V2nRdQ99XL24KEQPk6iTaEBA4J", {"name": "Pump Fun", "type": "AMM"}], ["6WiUDHaBgUPFTadxmEP9Ukwpk66N518xRF6WheL9EL92", {"name": "Printr Stake Pool", "type": "LOCKER"}], ["7yML4jaNdwfgcMtGfrUuiuZJX8DLNnrN447TbixrLEiB", {"name": "Pump Fun", "type": "AMM"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Copycat token": "warn", "Low Liquidity": "danger", "Creator history of rugged tokens": "danger", "Mint Authority still enabled": "danger", "Permanent Control Enabled": "danger", "Freeze Authority still enabled": "danger", "Top 10 holders high ownership": "danger", "Single holder ownership": "danger", "High ownership": "danger", "Mutable metadata": "warn", "Low amount of LP Providers": "warn"}
rugcheck holder0: {"address": "EJXGSX34DgUMyCZAVW3UycXixFgqo9mmqpNaoChCiu9R", "amount": 926506680106765, "decimals": 6, "pct": 92.6506680106765, "uiAmount": 926506680.106765, "uiAmountString": "926506680.106765", "owner": "33vHbRyszCxWRUYjP1V2nRdQ99XL24KEQPk6iTaEBA4J", "insider": false}