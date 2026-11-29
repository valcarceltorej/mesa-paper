EJECUCION 20261128_2240

RESUMEN
Equity final: 1000.00 (+0.0%)
Max drawdown: 0.0%
Pares vistos: 4529, pasan filtros: 3
Operaciones cerradas: 0, ganadoras: 0
Ganancia media: +0.0%, perdida media: +0.0%
Motivos de descarte:
   3898  volumen 1h < 50k$
    589  sin par en DexScreener
     19  riesgo critico segun RugCheck
     17  sin datos de seguridad (no se opera)
      5  top 10 holders > 20%
      2  mint no revocado
      2  red de insiders detectada
      1  score 0.19 < 0.60
      1  score 0.49 < 0.60
      1  freeze authority activo
      1  score 0.22 < 0.60

EMBUDO (de arriba abajo)
  tokens vistos:               1997
  evaluaciones con precio:     3940
  con volumen >= 50k$:         42
  pasan filtros de seguridad:  3
  aprobados por el Analyst:    0
  compras simuladas:           0

SEGUIMIENTO (que paso con los tokens que llegaron al analisis)
  n= 17  media    -3%  mediana    -2%  descartado: riesgo critico segun RugCheck  (a 60 min)
  n= 14  media    -3%  mediana    -2%  descartado: riesgo critico segun RugCheck  (a 180 min)
  n= 12  media   -14%  mediana    -0%  descartado: sin datos de seguridad (no se opera)  (a 60 min)
  n=  3  media   +16%  mediana   -15%  descartado: score bajo  (a 60 min)
  n=  3  media    -7%  mediana   -59%  descartado: top 10 holders > 20%  (a 60 min)
  n=  3  media    -0%  mediana    -0%  descartado: sin datos de seguridad (no se opera)  (a 180 min)
  n=  2  media    +0%  mediana    +0%  descartado: mint no revocado  (a 60 min)
  n=  2  media    -7%  mediana    -7%  descartado: score bajo  (a 180 min)
  n=  1  media    +1%  mediana    +1%  descartado: mint no revocado  (a 180 min)
  sin datos de precio posterior: 0

DIAGNOSTICO
{"tokens_vistos": 1997, "evaluaciones": 3940, "con_volumen": 42, "http_400": 66, "rugcheck_llamadas": 109, "error_red": 15, "ws_reconexiones": 6, "sin_par": 589}
known muestra: [["2LKjJWYqyWYEuQh36zv64ZMQUK5vVeG64dQkJamkpLSM", {"name": "Printr Stake Pool", "type": "LOCKER"}], ["6fJrnMnNf9cV1qLGRoTNxDxcwSactxSPhYZ2PnUp7nVu", {"name": "Pump Fun", "type": "AMM"}], ["7hbcs9hFnD1jAvCHXSPdUy6nSmMoNLD91FsuY6wHGgqk", {"name": "Creator", "type": "CREATOR"}]]
websocket: no close frame received or sent
rugcheck claves: ["creator", "creatorBalance", "creatorTokens", "deployPlatform", "detectedAt", "events", "fileMeta", "freezeAuthority", "graphInsidersDetected", "insiderNetworks", "knownAccounts", "launchpad", "lockerOwners", "lockerScanStatus", "lockers", "markets", "mint", "mintAuthority", "price", "risks", "rugged", "score", "score_normalised", "token", "tokenMeta", "tokenProgram", "tokenType", "token_extensions", "topHolders", "totalHolders", "totalLPProviders", "totalMarketLiquidity", "totalStableLiquidity", "transferFee", "validation", "verification"]
rugcheck riesgos vistos: {"Low Liquidity": "warn", "Copycat token": "warn", "Mint Authority still enabled": "danger", "Permanent Control Enabled": "danger", "Freeze Authority still enabled": "danger", "High holder concentration": "warn", "Mutable metadata": "warn"}
rugcheck holder0: {"address": "HvV5yJLHDjfzEQ54ELAYvDZX14KncRu4WPwMSYg4ZoG5", "amount": 929431550336158, "decimals": 6, "pct": 97.46599029508297, "uiAmount": 929431550.336158, "uiAmountString": "929431550.336158", "owner": "HhfvQG3rdCTju3BB4BLmuRRPSzNQc3FfPAgveeEZ8cVa", "insider": false}