# RouteGem
Cactus x GoogleDeepMind Hackathon

The original generate_hybrid used a single confidence threshold of 0.99 to decide between local and cloud — meaning almost every query fell back to Gemini, ignoring the edge model almost entirely.
We replaced this with a three-layer validation strategy that trusts the local model more intelligently:
Layer 1 — Confidence Threshold (lowered to 0.5)
Instead of the near-impossible 0.99 bar, we only fall back to cloud if the local model is genuinely uncertain. This alone dramatically improves the edge/cloud ratio without sacrificing much correctness.
Layer 2 — Empty Output Check
Even at high confidence, FunctionGemma sometimes produces no function call at all — just a text response. We catch this explicitly and route those to cloud rather than returning a useless result.
Layer 3 — Schema Validation
This is the core addition. We validate the local model's function call against the tool schema before trusting it. Specifically we check two things — first, that the tool name it returned actually exists in the provided tools list, and second, that all required arguments are present in the output. This catches hallucinations that the confidence score misses entirely, like when the model is 0.9 confident but returns the wrong tool name or drops a required parameter.
The result is a system that stays on-device whenever the output is verifiably correct, and only escalates to cloud when there's a clear, detectable reason not to trust local — rather than using a blanket high threshold that wastes cloud calls unnecessarily.
