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
      <p>Detect, name, score, and respond. A live defense pipeline for industrial control systems mapped to MITRE ATT&CK for ICS, with a human approval gate for high-risk actions.</p>
      <p>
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
| [Where Should the Supervisor of an LLM Agent Sit?](https://arxiv.org/abs/2612.00080) | arXiv:2612.00080, 2026 | [arXiv](https://arxiv.org/abs/2612.00080) · [PDF](https://arxiv.org/pdf/2612.00080) · [Code](https://github.com/veyselalevcan/agent-supervisor-placement) · [Dataset](https://doi.org/10.5281/zenodo.24557264) |
| [Zone-Partitioned Split Learning for Anomaly Detection in Industrial Control Systems: A Protocol-Fixed Evaluation of Detection, Resilience and Leakage](https://github.com/veyselalevcan/zone-partitioned-split-learning-ics) | IEEE OJIES (submitted) | [Code](https://github.com/veyselalevcan/zone-partitioned-split-learning-ics) · [Protocol](https://github.com/veyselalevcan/zone-partitioned-split-learning-ics/blob/main/DESIGN.md) · [Dataset](https://doi.org/10.5281/zenodo.24684448) |
| [A Decentralized Federated WGAN-GP Framework for Anomaly Detection in Industrial Control Systems](https://ieeexplore.ieee.org/abstract/document/11569888/) | IEEE Access, 2026 (published) | [IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/11569888/) · [DOI](https://doi.org/10.1109/ACCESS.2026.3704897) · [Code](https://github.com/veyselalevcan/OT-ICS-Cybersecurity-Federated-Learning-and-GenerativeAI) |
| [GRAD-RL: Autonomous Cyber-Physical Defense for Industrial Control Systems via Graph-Augmented Hybrid AI and MITRE ATT&CK-Aligned Threat Classification](https://github.com/veyselalevcan/GRAD-RL-Autonomous-Cyber-Physical-Defense-for-ICS) | IEEE Access (under review) | [Code](https://github.com/veyselalevcan/GRAD-RL-Autonomous-Cyber-Physical-Defense-for-ICS) · [Dataset](https://doi.org/10.5281/zenodo.20433521) |
| AI-Aware Threat Modeling for Secure Healthcare IoT (second author) | IEEE Access (under revision) | |
| [When Ship Sensors Lie: Testing Autonomous Cyber Defence on a Virtual Vessel](https://github.com/veyselalevcan/GRAD-RL--Maritime-Digital-Twin-testbed-MaCySTe) | [10th NATO NMIOTC Cyber Security Conference](https://nmiotc.nato.int/nmiotc-annual-conferences/cyber-security-conference/), 2026 | [Code](https://github.com/veyselalevcan/GRAD-RL--Maritime-Digital-Twin-testbed-MaCySTe) · [Dataset](https://doi.org/10.5281/zenodo.21130212) |
| [Beyond the Efficiency-Efficacy Dilemma: A Critical Analysis of Transferability in Adversarial Malware Detection](https://github.com/veyselalevcan/Adversarial_Machine_Learning) | [IEEE RTSI 2026](https://2026.ieee-rtsi.org/), Finland | [Code](https://github.com/veyselalevcan/Adversarial_Machine_Learning) |
| Communication-Efficient Federated Anomaly Detection Across the IT/OT DMZ: A Deployment Architecture for Industrial Control Systems | [IEEE ETFA 2026](https://etfa2026.ieee-ies.org/), Sweden | |
| Physics-Informed Generative AI-Framework for Secure Anomaly Detection in Class-Imbalanced Industrial Control Systems | [ARES 2026 workshop](https://www.ares-conference.eu/iwaps), Sweden | |

## Open datasets

| Dataset | What to look for |
|---------|------------------|
| [LLM Agent Supervisor Placement Logs](https://doi.org/10.5281/zenodo.24557264) | 287,919 event lines across 26,359 runs (v3) evaluating indirect prompt injection, runtime supervision, and OS-user isolation ([Code](https://github.com/veyselalevcan/agent-supervisor-placement)) |
| [Zone-Partitioned Split Learning ICS Artifacts](https://doi.org/10.5281/zenodo.24684448) | Protocol-fixed split learning and cross-campaign FL evaluation artifacts across SWaT, WADI, and HAI 20.07 ([Code](https://github.com/veyselalevcan/zone-partitioned-split-learning-ics)) |
| [GRFICSv3 MITRE-Annotated ICS Security Dataset](https://doi.org/10.5281/zenodo.20433521) | 90,728 samples from a chemical-process digital twin, with every attack mapped to MITRE ATT&CK for ICS |
| [GRAD-RL Maritime Dataset](https://doi.org/10.5281/zenodo.21130212) | Live telemetry and attack scenarios from the MaCySTe virtual ship |

All datasets are released under CC BY 4.0.

## Funding

My research is funded by the European Union under ANTIDOTE (101183162) and REMARKABLE (101086387), both Marie Skłodowska-Curie Actions projects, and under RECITALS (101168490), AIAS (101131292) and NITRO (101145872), with national funds from FCT under UID/6486/2025.

* * *

<br>

<p align="center">
  <b>Detect. Explain. Respond. Stress-test.</b><br>
  <a href="https://pt.linkedin.com/in/veyselalevcan">Connect on LinkedIn</a>
</p>
