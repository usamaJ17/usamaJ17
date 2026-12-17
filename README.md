<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&pause=1200&color=F75C7E&center=true&vCenter=true&width=620&lines=Hi%2C+I'm+Usama+Jalal+%F0%9F%91%8B;Test+Automation+Engineer+%40+Arbisoft;Playwright+%C2%B7+pytest+%C2%B7+Allure;Building+MCP+servers+%26+AI+agents" alt="Typing intro" />

<p>
  <a href="https://www.linkedin.com/in/usama-jalal17/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://pypi.org/user/usamaJ17/"><img src="https://img.shields.io/badge/PyPI-2_packages-3775A9?style=flat-square&logo=pypi&logoColor=white" alt="PyPI" /></a>
  <img src="https://img.shields.io/badge/Lahore,_PK-555?style=flat-square&logo=googlemaps&logoColor=white" alt="Lahore, Pakistan" />
  <img src="https://komarev.com/ghpvc/?username=usamaJ17&style=flat-square&color=blueviolet&label=profile+views" alt="Profile views" />
</p>

</div>

## About me

I'm a **Test Automation Engineer at [Arbisoft](https://arbisoft.com)**, where I've built test automation for client products such as:

- a **large-scale LMS**: a **Playwright + pytest** suite covering UI flows, report data validation, Allure dashboards and nightly CI pipelines
- a **global travel search platform**: **WebdriverIO** end-to-end automation for high-traffic search and booking flows
- an **ERP system**: **Cypress** automation for business workflows

Before QA I spent several years as a **full-stack Laravel/PHP developer**, so I still enjoy building the tools around the tests, not just the tests. These days I also build **AI agents and MCP servers** with Claude, OpenAI and Gemini.

- 🧪 Writing reliable end-to-end tests with **Playwright, pytest, WebdriverIO and Cypress**
- 🤖 Building **MCP servers and LLM agents** that take the busywork out of QA
- 📦 Publishing small open-source dev tools on **PyPI**
- 🌱 Learning: agentic workflows, test observability, better flaky-test triage

## Open-source contribution

<a href="https://github.com/evalstate/fast-agent"><img src="https://github-readme-stats.vercel.app/api/pin/?username=evalstate&repo=fast-agent&theme=radical&hide_border=true" alt="fast-agent" align="right" width="400" /></a>

**[fast-agent](https://github.com/evalstate/fast-agent)**: an MCP agent framework with ⭐ 4k+ stars

**[PR #517](https://github.com/evalstate/fast-agent/pull/517) (merged):** central API retry logic in `FastAgentLLM`

- Rate-limit (429) and overload (503) errors used to crash the app and wipe the conversation history plus any live browser/MCP sessions. Now they're retried with linear backoff across Google, OpenAI and Anthropic.
- Retry count is configurable through `FAST_AGENT_RETRIES`.
- Fatal errors such as an invalid API key are still raised straight away instead of being retried.
- OpenAI and Anthropic providers were standardized to raise exceptions, so one retry path covers every provider.

<br clear="right" />

## Volunteering & impact

🌍 **[In the MOOD for Climate Action](https://www.learningplanetinstitute.org/en/programs/inthemood-climate/)**: Learning Planet Institute (Paris), a UNESCO Category II institute

- A UN-certified program that combines climate science, purpose discovery and collective action through hands-on team projects.
- 🏆 **Our team finished 1st** with **[RIPPLENET](https://projects.learning-planet.org/projects/ripplenet-a-portable-household-flood-emerge-1/summary)**, a portable household flood-emergency system that gives flood-prone families safe drinking water, with no electricity or skilled technicians needed.
- Built for villages in District Dadu, Sindh, where 2022 floodwater rose 10–15 ft and outbreaks of waterborne disease followed.
- **My role:** prototype builder and external liaison in a 7-person team.

## Featured projects

<div align="center">

<a href="https://github.com/usamaJ17/pytest-web"><img src="https://github-readme-stats.vercel.app/api/pin/?username=usamaJ17&repo=pytest-web&theme=radical&hide_border=true" alt="pytest-web" width="410" /></a>
<a href="https://github.com/usamaJ17/jira-as-me-mcp"><img src="https://github-readme-stats.vercel.app/api/pin/?username=usamaJ17&repo=jira-as-me-mcp&theme=radical&hide_border=true" alt="jira-as-me-mcp" width="410" /></a>
<a href="https://github.com/usamaJ17/TestPilot-AI"><img src="https://github-readme-stats.vercel.app/api/pin/?username=usamaJ17&repo=TestPilot-AI&theme=radical&hide_border=true" alt="TestPilot-AI" width="410" /></a>
<a href="https://github.com/usamaJ17/ollama-mcp-client"><img src="https://github-readme-stats.vercel.app/api/pin/?username=usamaJ17&repo=ollama-mcp-client&theme=radical&hide_border=true" alt="ollama-mcp-client" width="410" /></a>

</div>

| Project | What it does |
|---|---|
| [**pytest-web**](https://github.com/usamaJ17/pytest-web) · [PyPI](https://pypi.org/project/pytest-web/) | Local web UI to discover, select and run pytest suites, with live pass/fail status, filters, env-var injection and on-demand Allure reports. |
| [**jira-as-me-mcp**](https://github.com/usamaJ17/jira-as-me-mcp) · [PyPI](https://pypi.org/project/jira-as-me-mcp/) | Jira Cloud MCP server for Claude that uses your own API token, so changes show up as made by you. |
| [**TestPilot-AI**](https://github.com/usamaJ17/TestPilot-AI) | AI QA co-pilot: user story → manual test cases → WebdriverIO specs with Page Objects and real, learned selectors. |
| [**ollama-mcp-client**](https://github.com/usamaJ17/ollama-mcp-client) | Connects any MCP server to local Ollama models. |
| [**Agora**](https://github.com/usamaJ17/Agora) | Open-source, algorithm-free social space built around chronological feeds and privacy. |

## Tech stack

**Testing & QA**

<p>
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white" alt="Playwright" />
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest" />
  <img src="https://img.shields.io/badge/WebdriverIO-EA5906?style=for-the-badge&logo=webdriverio&logoColor=white" alt="WebdriverIO" />
  <img src="https://img.shields.io/badge/Cypress-17202C?style=for-the-badge&logo=cypress&logoColor=white" alt="Cypress" />
  <img src="https://img.shields.io/badge/Allure-FF6B35?style=for-the-badge&logoColor=white" alt="Allure" />
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white" alt="Postman" />
</p>

**AI & agents**

<p>
  <img src="https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="Model Context Protocol" />
  <img src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude" />
  <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI" />
  <img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini" />
  <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama" />
</p>

**Languages, backend & tooling**

<p>
  <a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=py,ts,js,php,laravel,mysql,postgres,docker,aws,azure,githubactions,linux,git&perline=13" alt="Languages and tools" /></a>
</p>

## GitHub stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=usamaJ17&show_icons=true&theme=radical&hide_border=true" alt="GitHub stats" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=usamaJ17&layout=compact&theme=radical&hide_border=true" alt="Top languages" />

<img src="https://streak-stats.demolab.com/?user=usamaJ17&theme=radical&hide_border=true" alt="GitHub streak" />

</div>

---

<div align="center">
  <sub>Open to chats about test automation, MCP and developer tooling. <a href="https://www.linkedin.com/in/usama-jalal17/">Say hi on LinkedIn</a>.</sub>
</div>
