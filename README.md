<div align="center"> <img alt="AI Security" src="AISecurityLogo.png" width="200" /> </div> 
<div align="center"></div>
<br>
A curated collection of AI security resources, tools, frameworks, and research. 
This project provides comprehensive guidance for securing AI/ML systems, from
traditional machine learning to large language models and autonomous agents.

If you are working on AI systems at any scale, you may find these resources
useful for understanding threats, implementing defenses, and establishing
governance. 

## Contents

*   [Learning Resources](docs/learning.md)
*   [Governance & Standards](docs/governance.md)
*   [Offensive Security](docs/offensive.md)
*   [Defensive Security](docs/defensive.md)
*   [Research Papers](docs/research.md)
*   [Tools](docs/tools.md)

## Quick Reference

### Foundational Reading

*   [OWASP LLM Top 10](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
*   [OWASP ML Top 10](https://owasp.org/www-project-machine-learning-security-top-10/)
*   [MITRE ATLAS](https://atlas.mitre.org/)
*   [NIST AI Risk Management Framework](https://airc.nist.gov/AI_RMF_Knowledge_Base/AI_RMF)

### Standards & Frameworks

*   [ISO/IEC 42001](https://www.iso.org/standard/81230.html) - AI Management System
*   [Google SAIF](https://saif.google/) - Secure AI Framework
*   [OWASP AI Security Verification Standard](https://github.com/OWASP/AISVS)
*   [CSA AI Model Risk Framework](https://cloudsecurityalliance.org/artifacts/ai-model-risk-management-framework)

### Risk Taxonomies

*   [MITRE ATLAS](https://atlas.mitre.org/) - Adversarial Threat Landscape for AI
*   [NIST AI 100-2](https://csrc.nist.gov/publications/detail/white-paper/2023/03/08/adversarial-machine-learning-taxonomy-and-terminology/draft)
*   [MIT AI Risk Repository](https://airisk.mit.edu/)
*   [AI Incident Database](https://incidentdatabase.ai/)

## Tools

### Red Teaming

*   [garak](https://github.com/leondz/garak/) - LLM vulnerability scanner
*   [PyRIT](https://github.com/Azure/PyRIT) - Python Risk Identification Tool
*   [Agentic Security](https://github.com/msoedov/agentic_security/) - LLM red teaming kit
*   [promptfoo](https://github.com/promptfoo/promptfoo) - LLM testing and red teaming
*   [PurpleLlama](https://github.com/meta-llama/PurpleLlama) - Meta's LLM security tools

### Defensive

*   [LLM Guard](https://github.com/protectai/llm-guard) - Input/output security
*   [NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) - Programmable guardrails
*   [LlamaFirewall](https://github.com/meta-llama/PurpleLlama/tree/main/LlamaFirewall) - AI firewall
*   [ModelScan](https://github.com/protectai/modelscan) - Model security scanner

### Agent & MCP Security

*   [MCP-Scan](https://github.com/invariantlabs-ai/mcp-scan) - MCP server scanner
*   [Agentic Radar](https://github.com/splx-ai/agentic-radar) - Agent workflow scanner
*   [MCP Guardian](https://github.com/eqtylab/mcp-guardian/) - MCP access control

## Threat Categories

This collection addresses security concerns across the AI lifecycle:

**Model Security**
*   Adversarial examples and evasion attacks
*   Model extraction and stealing
*   Data poisoning and backdoors
*   Model inversion and privacy attacks

**LLM Security**
*   Prompt injection (direct and indirect)
*   Jailbreaking and safety bypass
*   Data exfiltration
*   Insecure output handling

**Agent Security**
*   Tool poisoning
*   Context manipulation
*   Privilege escalation
*   MCP server vulnerabilities

**Supply Chain**
*   Malicious model files (pickle, safetensors)
*   Dependency vulnerabilities
*   Training data poisoning

## Hands-on Resources

For practical learning:

*   [Damn Vulnerable MCP Server](https://github.com/harishsg993010/damn-vulnerable-MCP-server)
*   [AI Red Teaming Playground](https://github.com/microsoft/AI-Red-Teaming-Playground-Labs)
*   [AgentDojo](https://github.com/ethz-spylab/agentdojo)
*   [OWASP WrongSecrets LLM Challenge](https://wrongsecrets.herokuapp.com/challenge/32)

## Related Projects

*   [OWASP AI Exchange](https://genai.owasp.org/)
*   [Anthropic Claude Code Security Review](https://github.com/anthropics/claude-code-security-review)
*   [Dropbox LLM Security](https://github.com/dropbox/llm-security)

## Contributing

We welcome contributions from the security community.  Please read
[CONTRIBUTING.md](CONTRIBUTING.md) before submitting changes.

To add a new resource:

1.  Verify the resource is actively maintained
2.  Ensure it provides substantive security value
3.  Place it in the appropriate category
4.   Follow the existing format
5.  Submit a pull request with a clear description

## License

This project is licensed under the CC-BY 4.0 License.  See
[LICENSE](LICENSE) for details. 

<a rel="license" href="https://creativecommons.org/licenses/by/4.0/">
  <img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons. org/l/by/4. 0/88x31.png" />
</a>