from typing import Any, Dict, List, Optional

_BING_TOOL_NAMES = {
    "bing_custom_search",
    "bing_custom_search_preview",
    "bingcustomsearch",
    "bing_grounding",
}


class BingToolUsageEvaluator:
    id = "bing_tool_usage"

    def __init__(self, required_tool: str = "bing_custom_search"):
        self.required_tool = required_tool.lower()

    def __call__(
        self,
        *,
        response: Optional[Any] = None,
        tool_calls: Optional[List[Dict[str, Any]]] = None,
        output_items: Optional[List[Dict[str, Any]]] = None,
        **kwargs: Any,
    ) -> Dict[str, Any]:
        calls = self._extract_tool_calls(response, tool_calls, output_items)
        bing_calls = [c for c in calls if self._is_bing_tool(c)]
        used = len(bing_calls) > 0
        names = [self._tool_name(c) for c in calls]

        return {
            "bing_tool_usage": 1.0 if used else 0.0,
            "bing_tool_usage_result": "pass" if used else "fail",
            "bing_tool_usage_reason": (
                f"Agent invoked '{self.required_tool}' {len(bing_calls)} time(s)."
                if used
                else f"Agent did NOT invoke '{self.required_tool}'. "
                     f"Tools called: {names or 'none'}"
            ),
            "bing_tool_call_count": len(bing_calls),
            "total_tool_call_count": len(calls),
        }

    def _extract_tool_calls(self, response, tool_calls, output_items):
        if tool_calls:
            return tool_calls

        items = output_items
        if items is None and isinstance(response, dict):
            items = (
                response.get("output_items")
                or response.get("output")
                or response.get("items")
                or []
            )
        if items is None and isinstance(response, list):
            items = response
        if not items:
            return []

        calls = []
        for item in items:
            if not isinstance(item, dict):
                continue
            itype = (item.get("type") or "").lower()
            if "tool_call" in itype or itype.endswith("_call"):
                calls.append(item)
            for tc in item.get("tool_calls", []) or []:
                if isinstance(tc, dict):
                    calls.append(tc)
        return calls

    def _tool_name(self, call: Dict[str, Any]) -> str:
        return (
            call.get("name")
            or call.get("tool_name")
            or call.get("type")
            or (call.get("function") or {}).get("name")
            or ""
        ).lower()

    def _is_bing_tool(self, call: Dict[str, Any]) -> bool:
        name = self._tool_name(call)
        if not name:
            return False
        if name in _BING_TOOL_NAMES:
            return True
        return "bing" in name and "search" in namefrom typing import Any, Dict, List, Optional

_BING_TOOL_NAMES = {
    "bing_custom_search",
    "bing_custom_search_preview",
    "bingcustomsearch",
    "bing_grounding",
}


class BingToolUsageEvaluator:
    id = "bing_tool_usage"

    def __init__(self, required_tool: str = "bing_custom_search"):
        self.required_tool = required_tool.lower()

    def __call__(
        self,
        *,
        response: Optional[Any] = None,
        tool_calls: Optional[List[Dict[str, Any]]] = None,
        output_items: Optional[List[Dict[str, Any]]] = None,
        **kwargs: Any,
    ) -> Dict[str, Any]:
        calls = self._extract_tool_calls(response, tool_calls, output_items)
        bing_calls = [c for c in calls if self._is_bing_tool(c)]
        used = len(bing_calls) > 0
        names = [self._tool_name(c) for c in calls]

        return {
            "bing_tool_usage": 1.0 if used else 0.0,
            "bing_tool_usage_result": "pass" if used else "fail",
            "bing_tool_usage_reason": (
                f"Agent invoked '{self.required_tool}' {len(bing_calls)} time(s)."
                if used
                else f"Agent did NOT invoke '{self.required_tool}'. "
                     f"Tools called: {names or 'none'}"
            ),
            "bing_tool_call_count": len(bing_calls),
            "total_tool_call_count": len(calls),
        }

    def _extract_tool_calls(self, response, tool_calls, output_items):
        if tool_calls:
            return tool_calls

        items = output_items
        if items is None and isinstance(response, dict):
            items = (
                response.get("output_items")
                or response.get("output")
                or response.get("items")
                or []
            )
        if items is None and isinstance(response, list):
            items = response
        if not items:
            return []

        calls = []
        for item in items:
            if not isinstance(item, dict):
                continue
            itype = (item.get("type") or "").lower()
            if "tool_call" in itype or itype.endswith("_call"):
                calls.append(item)
            for tc in item.get("tool_calls", []) or []:
                if isinstance(tc, dict):
                    calls.append(tc)
        return calls

    def _tool_name(self, call: Dict[str, Any]) -> str:
        return (
            call.get("name")
            or call.get("tool_name")
            or call.get("type")
            or (call.get("function") or {}).get("name")
            or ""
        ).lower()

    def _is_bing_tool(self, call: Dict[str, Any]) -> bool:
        name = self._tool_name(call)
        if not name:
            return False
        if name in _BING_TOOL_NAMES:
            return True
        return "bing" in name and "search" in name