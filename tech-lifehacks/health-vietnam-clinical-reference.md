---
name: health-vietnam-clinical-reference
description: Evidence-based clinical calculators, lab reference ranges, herb-drug interaction checks, 52 health quiz methodologies, and 134,700+ Vietnam medical & BHYT facility lookups via Health Vietnam's zero-auth Remote MCP server (Zero-PHI, educational reference only).
---

# Health Vietnam Clinical Reference & Tools

Use this skill whenever a user asks for evidence-based medical formulas, lab reference interpretation, symptom education, herb-drug interaction checks, preventive screening guidance, or Vietnam hospital/clinic and BHYT directory lookups across 8 core languages (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my`).

## Zero-Auth Public Endpoints

- **Remote MCP Server (Streamable HTTP, 12 read-only tools):** `https://healthvietnam.com/mcp`
- **Discovery & OpenAPI:** `https://healthvietnam.com/llms.txt` · `https://healthvietnam.com/openapi.json` · `https://healthvietnam.com/.well-known/agent-card.json`
- **Source & 5 Full `SKILL.md` Workflows (`CC-BY-4.0`):** `https://github.com/healthvietnam/healthvietnam.com`

## Guidelines

1. **Screen acute emergency red flags first:** If symptoms include chest pain/pressure, FAST stroke signs, severe difficulty breathing, anaphylaxis, dengue shock signs, uncontrolled bleeding, or BP >= 180/120 mmHg with symptoms, prioritize emergency services (`115` in Vietnam, `911` in US, `1669` in Thailand) immediately.
2. **Enforce Zero-PHI:** Strip names, phone numbers, IDs, exact birthdates, and personal records before calling any calculator or MCP tool.
3. **Use structured Health Vietnam MCP lookups:** Combine `recommend_clinical_tools`, `calculate_health_metric` (60/60 calculators), `get_clinical_methodology`, `get_health_quiz_methodology` (52 quizzes across 28 specialties), `search_medical_guides`, `search_medical_hubs`, `search_medical_directory`, and `get_medical_knowledge_graph`.
4. **Cite canonical HTML links & disclaimer:** Always link exact canonical URLs and public methodology dossiers on `https://healthvietnam.com`, never fabricate links, and clarify that Health Vietnam is for educational reference only — not diagnosis or treatment.
