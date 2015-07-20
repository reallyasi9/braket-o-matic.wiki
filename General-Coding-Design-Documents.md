The general design philosophy for the Braket-o-Matic code follows this logic:

1. [[Team]]s play in
1. [[Game]]s, which are part of a
1. [[Tournament]].
1. [[User]]s fill out
1. [[Bracket]]s consisting of
1. [[PredictedGame]]s, which are checked against a
1. [[MasterBracket]] and scored.

Also,

* [[Expect-o-Matic]] automatically simulates possible tournament outcomes and records the expected win probabilities and earnings of each User.
* [[Excite-o-Matic]] works in tandem with Expect-o-Matic to determine for each User which teams to root on in active games based on increase in expected earnings.
* [[Predict-o-Matic]] allows users to manually predict or change the tournament outcome and observe the effects on the [[Leaderboard]]s.