# Agentic AI portfolio · Devon (Dihuan) Wang

I study Physics and Data Science at UC Berkeley. I'm interested in agentic AI as a practical instrument for scientific discovery and product engineering: a human sets the objective, steers and inspects the work, and makes the final decisions. These are selected examples of my collaboration with Codex in research and software development.

## Selected work

### 1. Agent-assisted experimental troubleshooting — semiconductor Hall effect

**Scientific computing · Hypothesis testing · Measurement uncertainty**

In a Hall effect laboratory experiment, the saved magnetic field did not vary as intended. I proposed a diagnostic hypothesis: could the field have been switching correctly while the acquisition software saved incorrect readings? I directed Codex to split the records by intended field state, compare current-normalized transverse voltages at matched temperatures, and visualize and quantify the results.

The measurements did not provide sufficient evidence to distinguish a logging problem from a field-switching or other measurement problem. I learned to treat the agent's computational output as inspectable evidence rather than a substitute for independent measurement.

[Read the case study and run the analysis](https://github.com/DevonWDH/hall-effect-agent-case-study)

![Hall effect diagnostic result](https://raw.githubusercontent.com/DevonWDH/hall-effect-agent-case-study/main/hall_voltage.png)

### 2. Weekend Field Guide — agent-assisted product engineering

**Product design · JavaScript · Live data integration · Iteration and deployment**

I used Codex to prototype, critique, and iterate on a student-oriented weekend exploration experience, then localized it to the San Francisco Bay Area. I directed revisions to make preference recognition transparent, connect online place listings and local forecasts, and restore the optional MBTI selector so it meaningfully affects the route.

The resulting application provides editable itineraries with estimated costs, travel times, source links, and route directions. The planning engine is deterministic; Codex was the development collaborator, not a runtime LLM.

[Try the live demo](https://weekend-field-guide-bay-area.devonwang9.chatgpt.site/) · [Explore the source and tests](https://github.com/DevonWDH/weekend-field-guide)

---

These projects reflect complementary interests: making scientific hypotheses testable and designing software that makes intermediate choices and evidence visible. This portfolio contains only selected work prepared for public sharing; additional research examples may be added over time.

**AI disclosure:** Codex assisted with implementation, data analysis, design iteration, testing, and documentation. Each linked repository describes the respective roles and limitations.
