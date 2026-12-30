https://github.com/user-attachments/assets/0e3b24c8-b45d-4bf1-8472-3215ba25907a

<p align="center">
  <img src="./assets/header.svg" width="100%" alt="Veysel Alevcan. AI security for industrial systems. A virtual ship, an industrial plant and a shield.">
</p>

<p align="center">
  <a href="https://pt.linkedin.com/in/veyselalevcan"><b>LinkedIn</b></a> &nbsp; / &nbsp;
  <a href="#publications"><b>Publications</b></a> &nbsp; / &nbsp;
  <a href="#open-datasets"><b>Datasets</b></a> &nbsp; / &nbsp;
  <a href="#start-here"><b>Code</b></a> &nbsp; / &nbsp;
  <a href="#copilot-agents-for-security-teams"><b>Copilot agents</b></a>
</p>

<br>

I'm **Veysel Alevcan**, an AI and cybersecurity researcher in Lisbon. I'm a PhD researcher at COPELABS, Lusófona University, and a researcher at PDMFC SA.

I build AI that protects industrial control systems (OT) and evaluate how LLM agents and AI models behave under attack: runtime supervision, indirect prompt injection defense, federated anomaly detection, and autonomous response with human-in-the-loop approval. The code, trained models, and datasets are open.

## Start here

<table>
  <tr>
    <td width="50%" valign="top">
      <sub>01 / AI SECURITY</sub>
      <h3><a href="https://github.com/veyselalevcan/agent-supervisor-placement">Where Should the Supervisor of an LLM Agent Sit?</a></h3>
      <p>Controlled study across 26,359 runs on indirect prompt injection, runtime supervisor placement, evidence-checked blocking, and OS-user isolation.</p>
      <p>
        <a href="https://arxiv.org/abs/2612.00080"><b>Read the paper (arXiv) →</b></a> &nbsp;·&nbsp;
        <a href="https://github.com/veyselalevcan/agent-supervisor-placement"><b>Repository →</b></a> &nbsp;·&nbsp;
        <a href="https://doi.org/10.5281/zenodo.24557264"><b>Dataset →</b></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <sub>02 / AUTONOMOUS DEFENSE (GRAD-RL)</sub>
      <h3><a href="https://github.com/veyselalevcan/GRAD-RL-Autonomous-Cyber-Physical-Defense-for-ICS">GRAD-RL: Cyber-Physical ICS Defense</a></h3>
      <p>Detect, name, score, and respond. A live defense pipeline for industrial control systems mapped to MITRE ATT&CK for ICS, with a human approval gate for high-risk actions. Published in IEEE Access (2026).</p>
      <p>
        <a href="https://ieeexplore.ieee.org/document/11851807"><b>Read the paper (IEEE) →</b></a> &nbsp;·&nbsp;
        <a href="https://github.com/veyselalevcan/GRAD-RL-Autonomous-Cyber-Physical-Defense-for-ICS"><b>Open the pipeline →</b></a> &nbsp;·&nbsp;
        <a href="https://github.com/veyselalevcan/GRAD-RL--Maritime-Digital-Twin-testbed-MaCySTe"><b>Maritime testbed →</b></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <sub>03 / FEDERATED LEARNING (FL + WGAN-GP)</sub>
      <h3><a href="https://github.com/veyselalevcan/OT-ICS-Cybersecurity-Federated-Learning-and-GenerativeAI">Federated WGAN-GP</a></h3>
      <p>Decentralized anomaly detection across industrial sites without sharing raw data, combining Federated Learning with WGAN-GP augmentation. Published in IEEE Access (2026).</p>
      <p>
        <a href="https://ieeexplore.ieee.org/abstract/document/11569888/"><b>Read the paper (IEEE) →</b></a> &nbsp;·&nbsp;
        <a href="https://github.com/veyselalevcan/OT-ICS-Cybersecurity-Federated-Learning-and-GenerativeAI"><b>Repository →</b></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <sub>04 / SPLIT & FEDERATED ICS LEARNING</sub>
      <h3><a href="https://github.com/veyselalevcan/zone-partitioned-split-learning-ics">Zone-Partitioned Split Learning for ICS</a></h3>
      <p>Protocol-fixed evaluation of IEC 62443 zone-partitioned split learning and cross-campaign federated anomaly detection on SWaT, WADI, and HAI 20.07.</p>
      <p>
        <a href="https://github.com/veyselalevcan/zone-partitioned-split-learning-ics"><b>Repository →</b></a> &nbsp;·&nbsp;
        <a href="https://github.com/veyselalevcan/zone-partitioned-split-learning-ics/blob/main/DESIGN.md"><b>Protocol →</b></a> &nbsp;·&nbsp;
        <a href="https://doi.org/10.5281/zenodo.24684448"><b>Dataset →</b></a>
      </p>
    </td>
  </tr>
</table>

## Securing AI agents

<table>
  <tr>
    <td width="33%" valign="top">
      <sub>05 / MCP SECURITY</sub>
      <h3><a href="https://github.com/veyselalevcan/mcp-security-gateway">MCP Security Gateway</a></h3>
      <p>A gateway between an AI agent and its MCP servers that checks every tool call with fixed rules and no language model. Research prototype with a technical report.</p>
      <p>
        <a href="https://github.com/veyselalevcan/mcp-security-gateway"><b>Repository →</b></a> &nbsp;·&nbsp;
        <a href="https://github.com/veyselalevcan/mcp-security-gateway/blob/HEAD/docs/report.md"><b>Report →</b></a>
      </p>
    </td>
    <td width="33%" valign="top">
      <sub>06 / CODING AGENTS</sub>
      <h3><a href="https://github.com/veyselalevcan/subagent-delegation-security">Security of Subagent Delegation</a></h3>
      <p>Does handing work to subagents add risk? Two studies on two models, with outcome records and a scripted demonstration of the controls.</p>
      <p>
        <a href="https://arxiv.org/abs/2612.41615"><b>Paper →</b></a> &nbsp;·&nbsp;
        <a href="https://github.com/veyselalevcan/subagent-delegation-security"><b>Repository →</b></a>
      </p>
    </td>
    <td width="33%" valign="top">
      <sub>07 / OT AGENTS</sub>
      <h3><a href="https://github.com/veyselalevcan/ot-agent-security">Defending LLM Agents That Write to Industrial Controllers</a></h3>
      <p>Layered defences on a simulated plant with 137 attack cases: harmful actions fell from 74.5% with no defence to 10.9%.</p>
      <p>
        <a href="https://arxiv.org/abs/2612.33286"><b>Paper →</b></a> &nbsp;·&nbsp;
        <a href="https://github.com/veyselalevcan/ot-agent-security"><b>Repository →</b></a> &nbsp;·&nbsp;
        <a href="https://doi.org/10.5281/zenodo.25295006"><b>Dataset →</b></a>
      </p>
    </td>
  </tr>
</table>

## Law search and water networks

<table>
  <tr>
    <td width="50%" valign="top">
      <sub>08 / LEGAL SEARCH</sub>
      <h3><a href="https://github.com/veyselalevcan/eu-law-search-assistant">EU Law Search Assistant</a></h3>
      <p>Local search over EU and Portuguese cybersecurity and data laws, including GDPR, NIS2, the Cyber Resilience Act and the AI Act, with cited answers. One model rewrite of an everyday question cut missed clauses from 50 to 15 of 75 GDPR questions, compared with the best free search.</p>
      <p>
        <a href="https://github.com/veyselalevcan/eu-law-search-assistant"><b>Repository →</b></a> &nbsp;·&nbsp;
        <a href="https://github.com/veyselalevcan/eu-law-search-assistant/blob/HEAD/docs/report.md"><b>Report →</b></a> &nbsp;·&nbsp;
        <a href="https://doi.org/10.5281/zenodo.25769071"><b>Zenodo →</b></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <sub>09 / WATER NETWORKS</sub>
      <h3><a href="https://github.com/veyselalevcan/ot-cascade">OT-Cascade: Water Network Attack Impact</a></h3>
      <p>Which areas lose water when a controller is compromised? 1,728 simulated attack scenarios on three networks, comparing local device data, the network graph and system dynamics.</p>
      <p>
        <a href="https://github.com/veyselalevcan/ot-cascade"><b>Repository →</b></a> &nbsp;·&nbsp;
        <a href="https://doi.org/10.5281/zenodo.25626764"><b>Dataset →</b></a>
      </p>
    </td>
  </tr>
</table>

## Copilot agents for security teams

Eight defensive Microsoft 365 Copilot agents, built with Copilot Agent Builder. Instructions, skills and knowledge sources are open, so you can rebuild any of them in your own tenant.

<p align="center">
  <a href="https://github.com/veyselalevcan/copilot-agents"><img src="./assets/copilot_agents.svg" width="100%" alt="An orchestrator agent routes security requests to seven specialists: OT incident triage, Azure and Entra, AWS IAM, Google Cloud IAM, GenAI cloud security, A2A security and agent governance."></a>
</p>

| Agent | What it does |
|-------|--------------|
| [OT Incident Triage Advisor](https://github.com/veyselalevcan/copilot-agents/tree/main/agents/ot-incident-triage) | Safety-first triage of OT and ICS incidents: ATT&CK for ICS, severity score, IEC 62443 and NIS2 checks |
| [Azure & Entra Security Advisor](https://github.com/veyselalevcan/copilot-agents/tree/main/agents/azure-entra-security) | Reviews Entra ID, Conditional Access and Azure RBAC; writes Sentinel KQL |
| [AWS IAM & Security Advisor](https://github.com/veyselalevcan/copilot-agents/tree/main/agents/aws-iam-security) | Least-privilege review of IAM policies and security findings |
| [Google Cloud IAM Advisor](https://github.com/veyselalevcan/copilot-agents/tree/main/agents/google-cloud-iam) | Reviews IAM bindings, service accounts and org policies |
| [GenAI Cloud Security Advisor](https://github.com/veyselalevcan/copilot-agents/tree/main/agents/genai-cloud-security) | Threat models generative AI apps and agents against the OWASP LLM Top 10 |
| [A2A Security Advisor](https://github.com/veyselalevcan/copilot-agents/tree/main/agents/a2a-security) | Threat review of agent-to-agent and MCP links, tool allow-lists |
| [Agent Governance Advisor](https://github.com/veyselalevcan/copilot-agents/tree/main/agents/agent-governance) | Agent inventory, owners, risk tiers and review cycles |
| [Security Agent Orchestrator](https://github.com/veyselalevcan/copilot-agents/tree/main/agents/security-agent-orchestrator) | Plans a request and writes handoff prompts for the right specialists |

<p><a href="https://github.com/veyselalevcan/copilot-agents"><b>Get the agents →</b></a></p>

## Research at a glance

<p align="center">
  <img src="./assets/research_overview.svg" width="100%" alt="Three research areas: OT and ICS cybersecurity, AI models and AI security, and the GRAD-RL pipeline that connects them.">
</p>

## Publications

| Paper | Venue | Links |
|-------|-------|-------|
| [Security of Subagent Delegation in Coding Agents: Risk Depends on the Model and the Attack](https://arxiv.org/abs/2612.41615) | arXiv:2612.41615, 2026 | [arXiv](https://arxiv.org/abs/2612.41615) · [PDF](https://arxiv.org/pdf/2612.41615) · [Code](https://github.com/veyselalevcan/subagent-delegation-security) |
| [Defending LLM Agents That Write to Industrial Controllers](https://arxiv.org/abs/2612.33286) | arXiv:2612.33286, 2026 | [arXiv](https://arxiv.org/abs/2612.33286) · [PDF](https://arxiv.org/pdf/2612.33286) · [Code](https://github.com/veyselalevcan/ot-agent-security) · [Dataset](https://doi.org/10.5281/zenodo.25295006) |
| [Where Should the Supervisor of an LLM Agent Sit?](https://arxiv.org/abs/2612.00080) | arXiv:2612.00080, 2026 | [arXiv](https://arxiv.org/abs/2612.00080) · [PDF](https://arxiv.org/pdf/2612.00080) · [Code](https://github.com/veyselalevcan/agent-supervisor-placement) · [Dataset](https://doi.org/10.5281/zenodo.24557264) |
| [Zone-Partitioned Split Learning for Anomaly Detection in Industrial Control Systems: A Protocol-Fixed Evaluation of Detection, Resilience and Leakage](https://github.com/veyselalevcan/zone-partitioned-split-learning-ics) | IEEE OJIES (submitted) | [Code](https://github.com/veyselalevcan/zone-partitioned-split-learning-ics) · [Protocol](https://github.com/veyselalevcan/zone-partitioned-split-learning-ics/blob/main/DESIGN.md) · [Dataset](https://doi.org/10.5281/zenodo.24684448) |
| [A Decentralized Federated WGAN-GP Framework for Anomaly Detection in Industrial Control Systems](https://ieeexplore.ieee.org/abstract/document/11569888/) | IEEE Access, 2026 (published) | [IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/11569888/) · [DOI](https://doi.org/10.1109/ACCESS.2026.3704897) · [Code](https://github.com/veyselalevcan/OT-ICS-Cybersecurity-Federated-Learning-and-GenerativeAI) |
| [GRAD-RL: MITRE ATT&CK Technique Attribution and Safety-Gated Response for Industrial Control Systems](https://ieeexplore.ieee.org/document/11851807) | IEEE Access, 2026 (early access) | [IEEE Xplore](https://ieeexplore.ieee.org/document/11851807) · [DOI](https://doi.org/10.1109/ACCESS.2026.3764938) · [Code](https://github.com/veyselalevcan/GRAD-RL-Autonomous-Cyber-Physical-Defense-for-ICS) · [Dataset](https://doi.org/10.5281/zenodo.20433521) |
| [When Ship Sensors Lie: Testing Autonomous Cyber Defence on a Virtual Vessel](https://github.com/veyselalevcan/GRAD-RL--Maritime-Digital-Twin-testbed-MaCySTe) | [10th NATO NMIOTC Cyber Security Conference](https://nmiotc.nato.int/nmiotc-annual-conferences/cyber-security-conference/), 2026 | [Code](https://github.com/veyselalevcan/GRAD-RL--Maritime-Digital-Twin-testbed-MaCySTe) · [Dataset](https://doi.org/10.5281/zenodo.21130212) |
| [Beyond the Efficiency-Efficacy Dilemma: A Critical Analysis of Transferability in Adversarial Malware Detection](https://arxiv.org/abs/2611.33243) | [IEEE RTSI 2026](https://2026.ieee-rtsi.org/), Finland | [Code](https://github.com/veyselalevcan/Adversarial_Machine_Learning) |
| [Communication-Efficient Federated Anomaly Detection Across the IT/OT DMZ: A Deployment Architecture for Industrial Control Systems](https://ieeexplore.ieee.org/abstract/document/11725204/) | [IEEE ETFA 2026](https://etfa2026.ieee-ies.org/), Sweden | |
| [Physics-Informed Generative AI-Framework for Secure Anomaly Detection in Class-Imbalanced Industrial Control Systems](https://link.springer.com/chapter/10.1007/978-3-032-37218-5_1) | [ARES 2026](https://www.ares-conference.eu/iwaps), Sweden | |

## Open datasets

| Dataset | What to look for |
|---------|------------------|
| [OT Agent Security Results](https://doi.org/10.5281/zenodo.25295006) | Per-case outcomes from 26 runs of layered defences for an LLM agent on a simulated plant; attack texts are withheld ([Code](https://github.com/veyselalevcan/ot-agent-security)) |
| [LLM Agent Supervisor Placement Logs](https://doi.org/10.5281/zenodo.24557264) | 287,919 event lines across 26,359 runs (v3) evaluating indirect prompt injection, runtime supervision, and OS-user isolation ([Code](https://github.com/veyselalevcan/agent-supervisor-placement)) |
| [Zone-Partitioned Split Learning ICS Artifacts](https://doi.org/10.5281/zenodo.24684448) | Protocol-fixed split learning and cross-campaign FL evaluation artifacts across SWaT, WADI, and HAI 20.07 ([Code](https://github.com/veyselalevcan/zone-partitioned-split-learning-ics)) |
| [GRFICSv3 MITRE-Annotated ICS Security Dataset](https://doi.org/10.5281/zenodo.20433521) | 90,728 samples from a chemical-process digital twin, with every attack mapped to MITRE ATT&CK for ICS |
| [GRAD-RL Maritime Dataset](https://doi.org/10.5281/zenodo.21130212) | Live telemetry and attack scenarios from the MaCySTe virtual ship |
| [When Water Controllers Are Hacked: A Dataset of Simulated Cyberattacks on Water Networks](https://doi.org/10.5281/zenodo.25626764) | Simulated controller attacks on the C-Town, Net6 and Richmond water networks: labels, features and model predictions ([Code](https://github.com/veyselalevcan/ot-cascade)) |

All datasets are released under CC BY 4.0.

## Funding

My research is funded by the European Union under AIAS (101131292), ANTIDOTE (101183162), RECITALS (101168490) and REMARKABLE (101086387), both Marie Skłodowska-Curie Actions projects, and with national funds from FCT under UID/6486/2025.

* * *

<br>

<p align="center">
  <b>Detect. Explain. Respond. Stress-test.</b><br>
  <a href="https://pt.linkedin.com/in/veyselalevcan">Connect on LinkedIn</a>
</p>
