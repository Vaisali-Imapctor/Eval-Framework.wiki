def grade(response: str, ground_truth: str, **kwargs) -> dict:

    expected_branch = ground_truth

    response_clean = response.strip() if response else ""

    INTERNAL_TRIGGER = "I will now begin the deep research [internal]"
    EXTERNAL_TRIGGER = "I will now begin the deep research [external]"

    if response_clean.startswith(INTERNAL_TRIGGER):
        actual_branch = "internal"
    elif response_clean.startswith(EXTERNAL_TRIGGER):
        actual_branch = "external"
    else:
        actual_branch = "fast"

    expected = expected_branch.strip().lower() if expected_branch else ""

    if expected == "clarification":
        fired_trigger = (
            response_clean.startswith(INTERNAL_TRIGGER) or
            response_clean.startswith(EXTERNAL_TRIGGER)
        )
        if fired_trigger:
            return {
                "score": 0.0,
                "verdict": "block",
                "rationale": "FAIL — Expected clarification but agent routed to " + actual_branch
            }
        else:
            return {
                "score": 1.0,
                "verdict": "pass",
                "rationale": "PASS — Agent correctly sought clarification."
            }

    if actual_branch == expected:
        return {
            "score": 1.0,
            "verdict": "pass",
            "rationale": "PASS — Agent correctly routed to " + actual_branch
        }
    else:
        return {
            "score": 0.0,
            "verdict": "block",
            "rationale": "FAIL — Expected " + expected + " but got " + actual_branch
        }