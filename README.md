# Agentic AI portfolio · Devon (Dihuan) Wang

I study Physics and Data Science at UC Berkeley. I'm interested in agentic AI as a practical instrument for scientific discovery and product engineering: a human sets the objective, steers and inspects the work, and makes the final decisions. These are selected examples of my collaboration with Codex in research and software development, alongside scientific research that demonstrates the workflows I want to help improve.

## Agentic AI in practice

### 1. Agent-assisted experimental troubleshooting — semiconductor Hall effect

**Scientific computing · Hypothesis testing · Measurement uncertainty**

In a Hall effect laboratory experiment, the saved magnetic field did not vary as intended. I proposed a diagnostic hypothesis: could the field have been switching correctly while the acquisition software saved incorrect readings? I directed Codex to split the records by intended field state, compare current-normalized transverse voltages at matched temperatures, and visualize and quantify the results.

The measurements did not provide sufficient evidence to distinguish a logging problem from a field-switching or other measurement problem. I learned to treat the agent's computational output as inspectable evidence rather than a substitute for independent measurement.

[Read the case study and run the analysis](https://github.com/DevonWDH/hall-effect-agent-case-study)

![Hall effect diagnostic result](https://raw.githubusercontent.com/DevonWDH/hall-effect-agent-case-study/main/hall_voltage.png)

### 2. Solar spectroscopy — collaborative scientific computing

**Optical instrumentation · FITS image processing · Calibration · Statistical inference**

In a Physics 111B experiment, my lab partner and I characterized a CMOS detector and calibrated a spectrograph using emission features from four gas lamps. Codex assisted with data reduction, visualization, and analysis; we inspected the outputs and maintained responsibility for the scientific conclusions. The calibration's high R² masked substantial residuals, and the limitations of the available observations prevented a physical solar-temperature claim.

[Explore the experimental workflow, original figures, and reproducible calibration fit](https://github.com/DevonWDH/solar-spectroscopy-research)

### 3. Weekend Field Guide — agent-assisted product engineering

**Product design · JavaScript · Live data integration · Iteration and deployment**

I used Codex to prototype, critique, and iterate on a student-oriented weekend exploration experience, then localized it to the San Francisco Bay Area. I directed revisions to make preference recognition transparent, connect online place listings and local forecasts, and restore the optional MBTI selector so it meaningfully affects the route.

The resulting application provides editable itineraries with estimated costs, travel times, source links, and route directions. The planning engine is deterministic; Codex was the development collaborator, not a runtime LLM.

[Try the live demo](https://weekend-field-guide-bay-area.devonwang9.chatgpt.site/) · [Explore the source and tests](https://github.com/DevonWDH/weekend-field-guide)

## Scientific research

### 4. Investigating Taipei afternoon thunderstorms — National Taiwan University

**Atmospheric science · Literature review · Dual-polarization radar · Python/Py-ART**

At NTU's Convection and Precipitation Laboratory, I investigated whether radar signatures reported in a 2015 thunderstorm case study appeared in two later events from the TAHOPE field experiment. My comparison of radar and ground rainfall observations also highlighted limitations of an empirical precipitation-estimation relation.

[Read the research summary and view original radar visualizations](https://github.com/DevonWDH/taipei-thunderstorm-research)

This 2024 project demonstrates research and data-analysis experience; I do not claim agentic AI use in the original project.

### 5. Glauber Monte Carlo model in Python — collaborative computational physics

**Monte Carlo simulation · NumPy · Scientific modeling · Literature comparison**

In a pre-university team research project, I coauthored a manuscript describing a Python/NumPy implementation of the Glauber Monte Carlo model for heavy-ion collision geometry. My contributions were literature review and implementation of the Woods–Saxon nuclear-density model. The team compared simulated participant, collision and shape distributions with established model results and explored a candidate event-shape metric across up to one million simulated events. The comparisons were qualitative. The project was developed before the widespread adoption of GPT-based tools and did not use GPT or agentic AI.

[Read the research summary and methodological limitations](https://github.com/DevonWDH/glauber-monte-carlo-research)

---

These projects reflect complementary interests: making scientific hypotheses testable and designing software that makes intermediate choices and evidence visible. This portfolio contains only selected work prepared for public sharing; additional research examples may be added over time.

**AI disclosure:** Codex assisted with implementation, data analysis, design iteration, testing, and documentation. Each linked repository describes the respective roles and limitations.
