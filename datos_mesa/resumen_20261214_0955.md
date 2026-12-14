EJECUCION 20261214_0955

RESUMEN
Equity final: 990.53 (-0.9%)
Max drawdown: -0.9%
Pares vistos: 5967, pasan filtros: 14
Operaciones cerradas: 1, ganadoras: 0
Ganancia media: +0.0%, perdida media: -11.8%
Motivos de descarte:
   5484  volumen 1h < 50k$
    420  sin par en DexScreener
     27  top 10 holders > 20%
     24  riesgo critico segun RugCheck
     16  red de insiders detectada
     11  mint no revocado
      3  score 0.14 < 0.60
      3  sin datos de seguridad (no se opera)
      2  score 0.41 < 0.60
      2  freeze authority activo
      2  score 0.45 < 0.60
      1  score 0.26 < 0.60
      1  score 0.18 < 0.60
      1  score 0.44 < 0.60
      1  score 0.49 < 0.60
      1  score 0.42 < 0.60
      1  score 0.11 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               2889
  evaluaciones con precio:     5547
  con volumen >= 50k$:         64
  pasan filtros de seguridad:  14
  aprobados por el Analyst:    1
  compras simuladas:           1

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 14  media   -53%  mediana   -51%  descartado: top 10 holders > 20%  (a 60 min)
  n= 10  media   -18%  mediana   -13%  descartado: score bajo  (a 60 min)
  n= 10  media    -3%  mediana    -0%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n=  7  media   -24%  mediana   -25%  descartado: score bajo  (a 180 min)
  n=  7  media    -6%  mediana    -0%  descartado: riesgo critico segun RugCheck  (a 180 min)
  n=  6  media   -78%  mediana   -85%  descartado: top 10 holders > 20%  (a 180 min)
  n=  4  media   -16%  mediana   -11%  descartado: red de insiders detectada  (a 60 min)
  n=  4  media    +0%  mediana    +0%  descartado: mint no revocado  (a 60 min)
  n=  1  media   -97%  mediana   -97%  operado  (a 60 min)
  n=  1  media   -98%  mediana   -98%  operado  (a 180 min)
  n=  1  media    +7%  mediana    +7%  descartado: sin datos de seguridad (no se opera)  (a 60 min)
  n=  1  media    +5%  mediana    +5%  descartado: red de insiders detectada  (a 180 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 2889, "evaluaciones": 5547, "con_volumen": 64, "rugcheck_llamadas": 64, "sin_par": 420, "ws_reconexiones": 4}
known muestra: [["4XKV2Ny2WwR1CfheMcmWNCHhvZBuZvUKgwdRkxmyXYUy", {"name": "Printr Stake Pool", "type": "LOCKER"}], ["4mPNGWP6RienYA3o3qZq48Gq9Uwjfa3xa8RZbqAcJ2ST", {"name": "Creator", "type": "CREATOR"}], ["5xHXMqanBzEsmZfaXwxvZ5EXk3XcvRybHRf3SQ7r7fbm", {"name": "Pump Fun AMM", "type": "AMM"}]]
websocket: server rejected WebSocket connection: HTTP 502
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Low Liquidity": "danger", "Copycat token": "warn", "Low amount of LP Providers": "warn", "Mint Authority still enabled": "danger", "Top 10 holders high ownership": "danger", "Single holder ownership": "danger", "Missing file metadata": "warn", "Mutable metadata": "warn", "High holder concentration": "warn", "Permanent Control Enabled": "danger", "Freeze Authority still enabled": "danger"}
rugcheck holder0: {"address": "GXrzTbiQpzrBV31vSAtT3KUfcXEAyXo979QYSWYvH1FN", "amount": 121596171255817, "decimals": 6, "pct": 12.478464987749586, "uiAmount": 121599350.044942, "uiAmountString": "121596171.255817", "owner": "GzWLpCgLit2ubZxHTBb3bmJek4cR1BMJitvBR3P7ZH1G", "insider": false}