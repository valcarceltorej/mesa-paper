EJECUCION 20261211_1128

RESUMEN
Equity final: 986.56 (-1.3%)
Max drawdown: -1.3%
Pares vistos: 5552, pasan filtros: 1
Operaciones cerradas: 1, ganadoras: 0
Ganancia media: +0.0%, perdida media: -16.8%
Motivos de descarte:
   5159  volumen 1h < 50k$
    358  sin par en DexScreener
     26  red de insiders detectada
     22  riesgo critico segun RugCheck
     15  top 10 holders > 20%
      9  mint no revocado
      3  sin datos de seguridad (no se opera)

EMBUDO (de arriba abajo)
  tokens vistos:               2741
  evaluaciones con precio:     5194
  con volumen >= 50k$:         35
  pasan filtros de seguridad:  1
  aprobados por el Analyst:    1
  compras simuladas:           1

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n=  9  media   -11%  mediana    -1%  descartado: red de insiders detectada  (a 60 min)
  n=  6  media   -64%  mediana   -66%  descartado: top 10 holders > 20%  (a 60 min)
  n=  6  media    -0%  mediana    -1%  descartado: mint no revocado  (a 60 min)
  n=  5  media   -73%  mediana   -94%  descartado: top 10 holders > 20%  (a 180 min)
  n=  3  media    -3%  mediana    -3%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n=  3  media    -0%  mediana    -0%  descartado: sin datos de seguridad (no se opera)  (a 60 min)
  n=  3  media    -0%  mediana    -1%  descartado: red de insiders detectada  (a 180 min)
  n=  2  media    -4%  mediana    -4%  descartado: riesgo critico segun RugCheck  (a 180 min)
  n=  2  media    -0%  mediana    -0%  descartado: mint no revocado  (a 180 min)
  n=  2  media    +1%  mediana    +1%  descartado: sin datos de seguridad (no se opera)  (a 180 min)
  n=  1  media   -98%  mediana   -98%  operado  (a 60 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 2741, "evaluaciones": 5194, "ws_reconexiones": 3, "sin_par": 358, "con_volumen": 35, "rugcheck_llamadas": 35}
known muestra: [["3He6e4sV9PGqT9X5i13KrvQjezKtewqKWYBUgGH5J7hh", {"name": "Meteora DAMM v2 Position", "type": "AMM"}], ["75u5oZQkD6yu9hqeFFecX8uESs41h76bRtydxmU7PhYR", {"name": "Creator", "type": "CREATOR"}], ["8MFw8XwUtrxrg2gHGbogDW889LJxyvZmv6hAUnPchQHL", {"name": "Pump Fun", "type": "AMM"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Low Liquidity": "danger", "Mint Authority still enabled": "danger", "Single holder ownership": "danger", "High holder concentration": "warn", "Missing file metadata": "warn", "Mutable metadata": "warn", "Permanent Control Enabled": "danger", "Freeze Authority still enabled": "danger", "Copycat token": "warn", "Top 10 holders high ownership": "danger"}
rugcheck holder0: {"address": "C9LGxK99S2uTKceVSVGxxxyCNCSa1tqyZnvFcDAPWwHJ", "amount": 955380130880246, "decimals": 6, "pct": 99.91872056531356, "uiAmount": 955380130.880246, "uiAmountString": "955380130.880246", "owner": "HWU7T1PYSJv1UK8bkFumq7jsvum46HXUgS8tQ4G93ZTL", "insider": false}