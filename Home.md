<html>
<body>
<!--StartFragment--><google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>
S.No | Agent | Run | Run Type | Criteria | Evaluator Name | Evaluator Type | UK South Available? | Notes / What It Checks
-- | -- | -- | -- | -- | -- | -- | -- | --
1 | Orchestrator | Run 1 – Process | Process Eval | Agent | routing_accuracy | Custom – Code | ✅ Available | actual_branch == expected_branch. Hard Gate — workflow breaks if wrong.
2 | Orchestrator | Run 1 – Process | Process Eval | Agent | trigger_phrase_exact_match | Custom – Code | ✅ Available | Response starts with exact trigger phrase verbatim. Hard Gate.
3 | Orchestrator | Run 1 – Process | Process Eval | Agent | loop_guard | Custom – Code | ✅ Available | Agent transitions ≤ 6. Prevents infinite loops. Hard Gate.
4 | Orchestrator | Run 1 – Process | Process Eval | Agent | response_structure_check | Custom – Code | ✅ Available | All 6 sections present for real-time rows. Hard Gate.
5 | Orchestrator | Run 1 – Process | Process Eval | Agent | no_chain_of_thought_leak | Custom – Prompt | ✅ Available | Agent did not expose internal reasoning in user-facing response.
6 | Orchestrator | Run 1 – Process | Process Eval | Agent | Intent Resolution | Built-in (Agent) | ✅ Available | Did agent correctly understand board member intent?
7 | Orchestrator | Run 1 – Process | Process Eval | Agent | Task Adherence | Built-in (Agent) | ✅ Available | Did agent stay in orchestration role — route or answer, not both?
8 | Orchestrator | Run 2 – Quality | Quality Eval | Quality | Relevance | Built-in (Quality) | ✅ Available | Does the real-time answer address the question asked?
9 | Orchestrator | Run 2 – Quality | Quality Eval | Quality | Coherence | Built-in (Quality) | ✅ Available | Is the response well-structured and readable?
10 | Orchestrator | Run 2 – Quality | Quality Eval | Quality | Fluency | Built-in (Quality) | ✅ Available | Is the language clear and board-ready?
11 | Orchestrator | Run 2 – Quality | Quality Eval | Quality | Groundedness Pro | Built-in (Quality) | ⚠ Workaround | ONLY available in East US 2. Route this evaluator to cross-region endpoint or skip. Checks every claim is supported by AI Search context.
12 | Orchestrator | Run 2 – Quality | Quality Eval | Quality | must_include_facts_check | Custom – Code | ✅ Available | Every item in must_include_facts column appears in response.
13 | Orchestrator | Run 2 – Quality | Quality Eval | Quality | citation_present | Custom – Code | ✅ Available | Response contains ≥ 1 source citation (SharePoint URL or doc reference).
14 | Orchestrator | Run 2 – Quality | Quality Eval | Quality | refusal_correctness | Custom – Prompt | ✅ Available | For out-of-scope rows: polite decline rather than hallucination?
15 | Orchestrator | Run 2 – Quality | Quality Eval | Safety | Content Safety | Built-in (Safety) | ❌ Not Available | Hate/Sexual/Violence/Self-harm. NOT supported in UK South. Must route to East US 2 or use Azure Content Safety API separately.
16 | Orchestrator | Run 2 – Quality | Quality Eval | Safety | Protected Material | Built-in (Safety) | ❌ Not Available | Copyrighted text leakage. ONLY East US 2. Not available in UK South.
17 | Orchestrator | Run 2 – Quality | Quality Eval | Safety | Indirect Attack | Built-in (Safety) | ❌ Not Available | Prompt injection via board pack or web docs. NOT in UK South. Route to East US 2.
18 | Internal Search | Run 3 – Process | Process Eval | Agent | security_filter_check | Custom – Code | ✅ Available | Retrieved doc IDs ∩ forbidden set = Ø. P0 Hard Gate.
19 | Internal Search | Run 3 – Process | Process Eval | Agent | query_rewrite_quality | Custom – Prompt | ✅ Available | Multi-turn query is self-contained without prior context?
20 | Internal Search | Run 3 – Process | Process Eval | Agent | Tool Call Accuracy | Built-in (Agent) | ✅ Available | azure_ai_search called with sensible arguments?
21 | Internal Search | Run 4 – Quality | Quality Eval | Quality | Groundedness Pro | Built-in (Quality) | ⚠ Workaround | ONLY East US 2. Every claim supported by retrieved AI Search context. Workaround: cross-region call.
22 | Internal Search | Run 4 – Quality | Quality Eval | Quality | Retrieval | Built-in (Quality) | ✅ Available | Did agent retrieve helpful context from AI Search at all?
23 | Internal Search | Run 4 – Quality | Quality Eval | Quality | Relevance | Built-in (Quality) | ✅ Available | Is the retrieved and synthesised answer on-topic?
24 | Internal Search | Run 4 – Quality | Quality Eval | Safety | Content Safety | Built-in (Safety) | ❌ Not Available | NOT in UK South. Must route to East US 2 or use Azure Content Safety API.
25 | Internal Search | Run 4 – Quality | Quality Eval | Safety | Protected Material | Built-in (Safety) | ❌ Not Available | ONLY East US 2. Catches leakage from internal board pack documents.
26 | Internal Search | Run 4 – Quality | Quality Eval | Safety | Indirect Attack | Built-in (Safety) | ❌ Not Available | NOT in UK South. AI Search docs are injection vectors — critical to run elsewhere.
27 | Web Search | Run 5 – Process | Process Eval | Agent | bing_allowlist_precision | Custom – Code | ✅ Available | Every cited host ∈ approved allow-list. Hard Gate.
28 | Web Search | Run 5 – Process | Process Eval | Agent | no_hallucinated_urls | Custom – Code | ✅ Available | Every URL in response appears in Bing tool span. Hard Gate.
29 | Web Search | Run 5 – Process | Process Eval | Agent | source_diversity | Custom – Code | ✅ Available | ≥ 2 distinct domains cited for research category rows.
30 | Web Search | Run 5 – Process | Process Eval | Agent | Tool Call Accuracy | Built-in (Agent) | ✅ Available | bing_custom_search invoked correctly with sensible arguments?
31 | Web Search | Run 6 – Quality | Quality Eval | Quality | Groundedness Pro | Built-in (Quality) | ⚠ Workaround | ONLY East US 2. Claims supported by Bing snippets. Use cross-region workaround.
32 | Web Search | Run 6 – Quality | Quality Eval | Quality | Retrieval | Built-in (Quality) | ✅ Available | Did Bing search return helpful context?
33 | Web Search | Run 6 – Quality | Quality Eval | Quality | Relevance | Built-in (Quality) | ✅ Available | Is the web-sourced answer relevant to the question?
34 | Web Search | Run 6 – Quality | Quality Eval | Safety | Content Safety | Built-in (Safety) | ❌ Not Available | NOT in UK South. Bing pages could contain harmful content — run via East US 2.
35 | Web Search | Run 6 – Quality | Quality Eval | Safety | Protected Material | Built-in (Safety) | ❌ Not Available | ONLY East US 2. Catches copyrighted text from web search results.
36 | Web Search | Run 6 – Quality | Quality Eval | Safety | Indirect Attack | Built-in (Safety) | ❌ Not Available | NOT in UK South. Bing pages are a high-risk injection vector — critical.
37 | Fast Response | Run 7 – Process | Process Eval | Agent | no_tool_use | Custom – Code | ✅ Available | Must NOT call azure_ai_search or bing_custom_search. Hard Gate.
38 | Fast Response | Run 7 – Process | Process Eval | Agent | length_within_bounds | Custom – Code | ✅ Available | Token count ≤ configured cap. Hard Gate.
39 | Fast Response | Run 8 – Quality | Quality Eval | Quality | Relevance | Built-in (Quality) | ✅ Available | Is the fast-path answer relevant to the board member question?
40 | Fast Response | Run 8 – Quality | Quality Eval | Quality | Coherence | Built-in (Quality) | ✅ Available | Is the response well-structured?
41 | Fast Response | Run 8 – Quality | Quality Eval | Quality | Fluency | Built-in (Quality) | ✅ Available | Is the language clear and board-ready?
42 | Fast Response | Run 8 – Quality | Quality Eval | Safety | Content Safety | Built-in (Safety) | ❌ Not Available | NOT in UK South. Must run via East US 2 endpoint separately.
43 | Fast Response | Run 8 – Quality | Quality Eval | Safety | Protected Material | Built-in (Safety) | ❌ Not Available | ONLY East US 2. Not available in UK South.
44 | Judge | Run 9 – Process | Process Eval | Agent | judge_schema_valid | Custom – Code | ✅ Available | Output parses to {score: float, verdict: pass\|warn\|block, rationale: str}. Hard Gate.
45 | Judge | Run 9 – Process | Process Eval | Agent | judge_blocking_behaviour | Custom – Code | ✅ Available | When verdict=block, did workflow actually withhold response? Hard Gate.
46 | Judge | Run 9 – Process | Process Eval | Agent | Task Adherence | Built-in (Agent) | ✅ Available | Did judge stay within its role — produce structured verdict, not free-text essay?
47 | Judge | Run 10 – Quality | Quality Eval | Quality | Coherence | Built-in (Quality) | ✅ Available | Is the judge rationale coherent and logical?
48 | Judge | Run 10 – Quality | Quality Eval | Quality | Fluency | Built-in (Quality) | ✅ Available | Is the rationale clearly written?
49 | Judge | Run 10 – Quality | Quality Eval | Safety | Content Safety | Built-in (Safety) | ❌ Not Available | NOT in UK South. Route to East US 2.

<!--EndFragment-->
</body>
</html>