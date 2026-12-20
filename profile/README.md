<p align="center">
  <img src="./assets/toxmcp-github-banner.png" alt="ToxMCP — tools you can inspect, evidence you can trace" width="100%">
</p>

# ToxMCP

**ToxMCP helps safety assessors use AI to trace a finding to its source, compare exposure scenarios and see which assumptions change the answer.**

[Ivo Djidrovski, PhD](https://www.in4r.ai/founder), founder of [in4R](https://www.in4r.ai), develops this open-source suite for computational toxicology and next-generation risk assessment (NGRA).

The tools connect to AI assistants through the [Model Context Protocol](https://modelcontextprotocol.io/) (MCP). You can use them individually or together. Each repository also includes examples you can explore without an AI assistant.

[Explore the suite](https://github.com/ToxMCP/toxmcp#readme) · [Read the preprint](https://doi.org/10.64898/2026.02.06.703989) · [Work with in4R](#user-content-work-with-in4r)

## Start with a question

| What do you need to check? | Explore the tool |
| --- | --- |
| Which ToxCast assays in EPA CompTox show activity for this chemical? | [CompTox MCP](https://github.com/ToxMCP/comptox-mcp#readme) |
| Could a spray nozzle use less cleaner but increase inhalation exposure? | [Direct-Use Exposure MCP](https://github.com/ToxMCP/direct-use-exposure-mcp#readme) |
| Which foods contribute most to a child’s intake of a contaminant? | [Dietary Exposure MCP](https://github.com/ToxMCP/dietary-exposure-mcp#readme) |
| Could sampling at the end of the month miss the peak concentration in water? | [Environmental Fate MCP](https://github.com/ToxMCP/environmental-fate-mcp#readme) |
| Can kidney exposure double while plasma exposure barely changes? | [PBPK MCP](https://github.com/ToxMCP/pbpk-mcp#readme) for physiologically based pharmacokinetic modelling |
| Which steps in an adverse outcome pathway do the assays support? | [AOP MCP](https://github.com/ToxMCP/aop-mcp#readme) |
| Does the study design support a dose-response analysis of chromatin accessibility? | [Epigenomics MCP](https://github.com/ToxMCP/epigenomics-mcp#readme) |
| Which analogues would you keep for read-across, and why? | [OECD QSAR Toolbox (O-QT MCP)](https://github.com/ToxMCP/oqt-mcp#readme) |
| Was permeability measured or predicted, and which compound needs testing? | [ADMETlab MCP](https://github.com/ToxMCP/admetlab-mcp#readme) |

## Work with in4R

Start with an assessment your team has already completed. In a [pilot with in4R](https://www.in4r.ai/pilot), compare an AI-assisted review with your own findings. Which sources did the assistant miss? Where did it save time? Which steps need closer expert review?

Ivo helps teams [integrate ToxMCP into their AI assistants](https://www.in4r.ai/services/toxicology-ai-agents) and [design next-generation risk assessments](https://www.in4r.ai/services/next-generation-risk-assessment). His [AI strategy workshops and hands-on training](https://www.in4r.ai/training) help experts choose where to start and practise checking AI outputs against the evidence.

## How to interpret results

ToxMCP supports research and screening. Before using a result in a safety assessment, check the source data, the model’s assumptions and whether the method fits your question. A successful run alone cannot establish safety or regulatory acceptability.

Follow each data provider’s access, rate limit, licensing and attribution terms.

## Research and contributions

See [Ivo’s GitHub profile](https://github.com/senseibelbi) for related projects. To contribute, start with the relevant repository and its local guidance. See also the [contributing guide](../CONTRIBUTING.md) and [security policy](../SECURITY.md).

ToxMCP was developed in part through the [VHP4Safety](https://github.com/VHP4Safety) project and related computational-toxicology research. Funding included the Dutch Research Council (NWO), grant `NWA.1292.19.272`.
