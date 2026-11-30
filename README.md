# Apex-Ultra V8 V144 — BTC race bot (btc-race-4h-20261129-1500)

5-layer Apex-Ultra V8 scalper for the BTC 4h race: L1 anti-chop (range/ER gate), L2 trend + pure-liquidity filter (EMA 17/41, ROC(35) >= 48, pureL +8 win22, anti-chase ROC(10) < 77), L3 per-bar $300 scale-in, L4 stop -130 / trailing 180 (arm +30) with $120 staged exits, L5 quota engine (probe $185.50 while filled trades < 20, trim $315 / re-buy $312 on +$300, stale-hold exit in b42 form).

- Probe: $185.50, cooldown 12 bars, gate `filledTrades < 20` (probe only; trend entry outside the gate)
- Tranche: $300/bar, target $1000, buy slippage 12 bps, sell slippage 100 bps
- Stop: -130 bps, trailing 180 bps from peak (arms at +30 bps)

Grade-local: pending.
