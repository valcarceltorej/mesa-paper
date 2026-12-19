EJECUCION 20261219_0106

RESUMEN
Equity final: 1000.00 (+0.0%)
Max drawdown: 0.0%
Pares vistos: 8722, pasan filtros: 4
Operaciones cerradas: 0, ganadoras: 0
Ganancia media: +0.0%, perdida media: +0.0%
Motivos de descarte:
   8416  volumen 1h < 50k$
    262  sin par en DexScreener
     35  red de insiders detectada
     21  top 10 holders > 20%
      8  riesgo critico segun RugCheck
      2  score 0.35 < 0.60
      1  score 0.11 < 0.60
      1  sin datos de seguridad (no se opera)
      1  score 0.43 < 0.60
      1  dev vinculado a rugs

EMBUDO (de arriba abajo)
  tokens vistos:               3919
  evaluaciones con precio:     8460
  con volumen >= 50k$:         44
  pasan filtros de seguridad:  4
  aprobados por el Analyst:    0
  compras simuladas:           0

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 17  media   -31%  mediana   -38%  descartado: top 10 holders > 20%  (a 60 min)
  n= 14  media   -25%  mediana    -9%  descartado: red de insiders detectada  (a 60 min)
  n=  9  media   -45%  mediana   -49%  descartado: top 10 holders > 20%  (a 180 min)
  n=  4  media   -18%  mediana    -3%  descartado: score bajo  (a 60 min)
  n=  4  media   -20%  mediana    -8%  descartado: score bajo  (a 180 min)
  n=  4  media   -33%  mediana   -21%  descartado: red de insiders detectada  (a 180 min)
  n=  1  media    +0%  mediana    +0%  descartado: sin datos de seguridad (no se opera)  (a 60 min)
  n=  1  media    +0%  mediana    +0%  descartado: sin datos de seguridad (no se opera)  (a 180 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 3919, "evaluaciones": 8460, "con_volumen": 44, "rugcheck_llamadas": 44, "sin_par": 262, "ws_reconexiones": 2}
known muestra: [["2eQ9t55Xc7vUZPam5FM3QmQbP6285kRWLq9dnwEEuwSt", {"name": "Pump Fun", "type": "AMM"}], ["3kzBRWPLK714ju7X2VrtgxLp4e1JvQsf3hDBJKpmFbZK", {"name": "Pump Fun", "type": "AMM"}], ["BAKh2JbtPfJiNQFVBEo7fLFiKT2UgmNDm5KfAkHvuQFy", {"name": "Printr Stake Pool", "type": "LOCKER"}]]
websocket: server rejected WebSocket connection: HTTP 502
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Low Liquidity": "warn", "Low amount of LP Providers": "warn", "Mint Authority still enabled": "danger", "Creator history of rugged tokens": "danger"}
rugcheck holder0: {"address": "BZGPGLA7oVURowgrqrptXaz1ayvFEQKfbt8rMiAoQtVd", "amount": 719733118508804, "decimals": 6, "pct": 71.97331185088039, "uiAmount": 723440580.05471, "uiAmountString": "719733118.508804", "owner": "2eQ9t55Xc7vUZPam5FM3QmQbP6285kRWLq9dnwEEuwSt", "insider": false}