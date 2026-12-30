EJECUCION 20261230_0232

RESUMEN
Equity final: 1000.00 (+0.0%)
Max drawdown: 0.0%
Pares vistos: 11762, pasan filtros: 12
Operaciones cerradas: 0, ganadoras: 0
Ganancia media: +0.0%, perdida media: +0.0%
Motivos de descarte:
  11181  volumen 1h < 50k$
    532  sin par en DexScreener
     23  top 10 holders > 20%
     20  riesgo critico segun RugCheck
     19  red de insiders detectada
     10  mint no revocado
      3  dev vinculado a rugs
      2  score 0.43 < 0.60
      2  score 0.46 < 0.60
      1  score 0.34 < 0.60
      1  score 0.45 < 0.60
      1  score 0.35 < 0.60
      1  score 0.09 < 0.60
      1  score 0.42 < 0.60
      1  score 0.33 < 0.60
      1  score 0.11 < 0.60
      1  score 0.17 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               5266
  evaluaciones con precio:     11230
  con volumen >= 50k$:         49
  pasan filtros de seguridad:  12
  aprobados por el Analyst:    0
  compras simuladas:           0

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 11  media   -40%  mediana   -41%  descartado: top 10 holders > 20%  (a 60 min)
  n= 10  media    -8%  mediana    -3%  descartado: score bajo  (a 60 min)
  n=  9  media    +0%  mediana    +0%  descartado: mint no revocado  (a 60 min)
  n=  8  media   -11%  mediana    -2%  descartado: red de insiders detectada  (a 60 min)
  n=  7  media   -22%  mediana   -40%  descartado: top 10 holders > 20%  (a 180 min)
  n=  6  media    -1%  mediana    +0%  descartado: red de insiders detectada  (a 180 min)
  n=  5  media    -2%  mediana    -4%  descartado: score bajo  (a 180 min)
  n=  4  media    +1%  mediana    +2%  descartado: mint no revocado  (a 180 min)
  n=  2  media   -49%  mediana   -49%  descartado: dev vinculado a rugs  (a 60 min)
  n=  1  media   -81%  mediana   -81%  descartado: dev vinculado a rugs  (a 180 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 5266, "evaluaciones": 11230, "con_volumen": 49, "rugcheck_llamadas": 49, "sin_par": 532, "ws_reconexiones": 1}
known muestra: [["4FG14hZzriitk5Myjz9cxjHU1KJaYmDY9hsxHiLPF5UL", {"name": "Pump Fun", "type": "AMM"}], ["8qfqAfyW8aBXjR1CcZyYpVu4BxPteUb8Hh1hJep4ShAJ", {"name": "Pump Fun", "type": "AMM"}], ["9EAVtPeHpHmGByJtzbCGjroQG5YXW7febJnVtaTeLgoJ", {"name": "Creator", "type": "CREATOR"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Low Liquidity": "danger", "Mint Authority still enabled": "danger", "Single holder ownership": "danger", "High holder concentration": "warn", "Missing file metadata": "warn", "Mutable metadata": "warn", "Top 10 holders high ownership": "danger", "High market cap per holder": "warn", "High ownership": "danger", "Creator history of rugged tokens": "danger", "High holder correlation": "warn", "Low amount of LP Providers": "warn"}
rugcheck holder0: {"address": "JBzCGQuedn84RiuZ9gvRWAcQjdPmrcVjfD9SGtAbMEQJ", "amount": 927713384167558, "decimals": 6, "pct": 92.7713384167558, "uiAmount": 927713384.167558, "uiAmountString": "927713384.167558", "owner": "4FG14hZzriitk5Myjz9cxjHU1KJaYmDY9hsxHiLPF5UL", "insider": false}