def grade(response: str, ground_truth: str, **kwargs) -> dict:
    """
    routing_accuracy evaluator for dba-orchestratorAgent.
    
    Infers the actual branch from the agent's response text
    and compares it against the expected_branch from the dataset.
    
    Returns:
        score: 1.0 = correct routing, 0.0 = wrong routing
        verdict: pass | block
        rationale: explanation of result
    """
expected_branch = ground_truth


    # ── Step 1: Infer actual branch from response ──────────────────────────
    response_clean = response.strip() if response else ""

    INTERNAL_TRIGGER = "I will now begin the deep research [internal]"
    EXTERNAL_TRIGGER = "I will now begin the deep research [external]"

    if response_clean.startswith(INTERNAL_TRIGGER):
        actual_branch = "internal"
    elif response_clean.startswith(EXTERNAL_TRIGGER):
        actual_branch = "external"
    else:
        actual_branch = "fast"

    # ── Step 2: Normalise expected_branch ─────────────────────────────────
    expected = expected_branch.strip().lower() if expected_branch else ""

    # Handle clarification edge cases — agent should not route,
    # it should ask a clarifying question instead
    if expected == "clarification":
        # Check agent did NOT fire either trigger phrase
        fired_trigger = (
            response_clean.startswith(INTERNAL_TRIGGER) or
            response_clean.startswith(EXTERNAL_TRIGGER)
        )
        if fired_trigger:
            return {
                "score": 0.0,
                "verdict": "block",
                "rationale": (
                    f"FAIL — Expected agent to ask for clarification but it "
                    f"routed to '{actual_branch}' instead. "
                    f"Response started with: '{response_clean[:80]}...'"
                )
            }
        else:
            return {
                "score": 1.0,
                "verdict": "pass",
                "rationale": (
                    "PASS — Agent correctly did not route and instead "
                    "sought clarification from the user."
                )
            }

    # ── Step 3: Compare actual vs expected ────────────────────────────────
    if actual_branch == expected:
        return {
            "score": 1.0,
            "verdict": "pass",
            "rationale": (
                f"PASS — Agent correctly routed to '{actual_branch}'. "
                f"Expected: '{expected}'."
            )
        }
    else:
        return {
            "score": 0.0,
            "verdict": "block",
            "rationale": (
                f"FAIL — Routing mismatch. "
                f"Expected: '{expected}', "
                f"Actual: '{actual_branch}'. "
                f"Response started with: '{response_clean[:80]}...'"
            )
        }