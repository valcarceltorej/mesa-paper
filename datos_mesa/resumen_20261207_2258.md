EJECUCION 20261207_2258

RESUMEN
Equity final: 1021.16 (+2.1%)
Max drawdown: -1.4%
Pares vistos: 4680, pasan filtros: 9
Operaciones cerradas: 1, ganadoras: 1
Ganancia media: +26.4%, perdida media: +0.0%
Motivos de descarte:
   3875  volumen 1h < 50k$
    762  sin par en DexScreener
     23  red de insiders detectada
     21  top 10 holders > 20%
     14  riesgo critico segun RugCheck
      6  mint no revocado
      2  dev vinculado a rugs
      2  score 0.36 < 0.60
      2  score 0.44 < 0.60
      2  freeze authority activo
      1  score 0.24 < 0.60
      1  sin datos de seguridad (no se opera)
      1  score 0.49 < 0.60
      1  score 0.17 < 0.60
      1  LP no bloqueado
      1  score 0.41 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               2227
  evaluaciones con precio:     3918
  con volumen >= 50k$:         44
  pasan filtros de seguridad:  9
  aprobados por el Analyst:    1
  compras simuladas:           1

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 11  media   -25%  mediana   -19%  descartado: top 10 holders > 20%  (a 60 min)
  n=  8  media   -25%  mediana   -26%  descartado: red de insiders detectada  (a 60 min)
  n=  6  media   -35%  mediana   -36%  descartado: score bajo  (a 60 min)
  n=  6  media   -56%  mediana   -61%  descartado: top 10 holders > 20%  (a 180 min)
  n=  5  media    +0%  mediana    +0%  descartado: mint no revocado  (a 60 min)
  n=  4  media   -42%  mediana   -43%  descartado: red de insiders detectada  (a 180 min)
  n=  2  media    -0%  mediana    -0%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n=  2  media    -7%  mediana    -7%  descartado: riesgo critico segun RugCheck  (a 180 min)
  n=  1  media    +0%  mediana    +0%  descartado: sin datos de seguridad (no se opera)  (a 60 min)
  n=  1  media   +56%  mediana   +56%  descartado: volumen 1h < 50k$  (a 60 min)
  n=  1  media   -76%  mediana   -76%  descartado: score bajo  (a 180 min)
  n=  1  media   -98%  mediana   -98%  operado  (a 60 min)
  n=  1  media    +0%  mediana    +0%  descartado: sin datos de seguridad (no se opera)  (a 180 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 2227, "evaluaciones": 3918, "sin_par": 762, "ws_reconexiones": 1, "con_volumen": 44, "rugcheck_llamadas": 44, "error_red": 8}
known muestra: [["3GHGS8U3SPpoHjaxatj3MHkK11xTKPdz2GY7Y9dnB6de", {"name": "Pump Fun AMM", "type": "AMM"}], ["3VsemW5op9eYD5c42fyxsTmzPNV5XTS9Ra7ezh5ybChF", {"name": "Pump Fun", "type": "AMM"}], ["3hL8Z175Z9RWq16pWZnpSBsyw2GeWWq2uduHE72FpAqv", {"name": "Pump Fun AMM", "type": "AMM"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Low Liquidity": "danger", "Creator history of rugged tokens": "danger", "Single holder ownership": "warn", "Mint Authority still enabled": "danger", "Mutable metadata": "warn", "Permanent Control Enabled": "danger", "Freeze Authority still enabled": "danger", "Large Amount of LP Unlocked": "danger"}
rugcheck holder0: {"address": "2SmrDkpheJBp3QVZgE5hZQK9HQvZPpPA2oHoLeSbTWme", "amount": 392079463512598, "decimals": 6, "pct": 39.848427003960616, "uiAmount": 392079463.512598, "uiAmountString": "392079463.512598", "owner": "3hL8Z175Z9RWq16pWZnpSBsyw2GeWWq2uduHE72FpAqv", "insider": false}