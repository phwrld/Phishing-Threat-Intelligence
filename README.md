# Phishing Threat Intelligence

### `CYBER THREAT INTELLIGENCE // OSINT // PHISHING ANALYSIS`

<p align="center">
  <img src="https://img.shields.io/badge/PROJECT-CTI-00FF9C?style=for-the-badge" />
  <img src="https://img.shields.io/badge/STATUS-IN%20PROGRESS-yellow?style=for-the-badge" />
  <img src="https://img.shields.io/badge/FOCUS-PHISHING-red?style=for-the-badge" />
</p>

---

## `01 // SOBRE O PROJETO | ABOUT THE PROJECT`

**PT-BR**

Este repositório documenta uma investigação de Cyber Threat Intelligence (CTI) focada em uma campanha real de spearphishing.

O objetivo é analisar a campanha, compreender seu vetor de ataque, identificar Indicadores de Comprometimento (IOCs) e mapear técnicas utilizadas com base no framework MITRE ATT&CK.

**EN**

This repository documents a Cyber Threat Intelligence investigation focused on a real-world spearphishing campaign.

The objective is to analyze the campaign, understand its attack vector, identify Indicators of Compromise (IOCs), and map observed techniques using the MITRE ATT&CK framework.

**Research case:** AA21-148A  
**Primary sources:** CISA and FBI  
**Campaign period:** May 2021

## `02 // OBJETIVOS DA INVESTIGAÇÃO | INVESTIGATION OBJECTIVES`

**PT-BR**
- Analisar o contexto e os detalhes da campanha.
- Compreender o vetor de ataque e o fluxo de execução.
- Identificar e documentar Indicadores de Comprometimento.
- Realizar enriquecimento passivo de IOCs utilizando fontes OSINT.
- Mapear técnicas e táticas no MITRE ATT&CK.
- Desenvolver um relatório estruturado de Threat Intelligence.

**EN**
- Analyze the campaign context and details.
- Understand the attack vector and execution flow.
- Identify and document Indicators of Compromise.
- Perform passive IOC enrichment using OSINT sources.
- Map tactics and techniques to MITRE ATT&CK.
- Develop a structured Threat Intelligence report.

## `03 // ESCOPO DA INVESTIGAÇÃO | INVESTIGATION SCOPE`

| Área | Foco |
|---|---|
| Threat Context | Contexto da campanha e atribuição |
| Attack Vector | Spearphishing e ISO malicioso |
| IOC Analysis | Domínios, IPs, URLs e hashes |
| OSINT | Enriquecimento passivo de indicadores |
| MITRE ATT&CK | Táticas e técnicas |
| Reporting | Análise e conclusões técnicas |

## `04 // ESTRUTURA DO REPOSITÓRIO | REPOSITORY STRUCTURE`

```text
Phishing-Threat-Intelligence/
│
├── README.md
├── campaign-overview.md
├── analysis.md
├── ioc-enrichment.md
│
├── iocs/
│   └── indicators.csv
│
├── mitre/
│   └── attack-mapping.md
│
├── references/
│   └── sources.md
│
├── reports/
│   └── threat-intelligence-report.md
│
└── screenshots/
```

## `05 // METODOLOGIA | METHODOLOGY`

**PT-BR**

A investigação segue um fluxo estruturado de CTI:

1. Identificação e contextualização da campanha.
2. Análise do vetor de ataque.
3. Extração e documentação de IOCs.
4. Enriquecimento passivo utilizando OSINT.
5. Mapeamento no MITRE ATT&CK.
6. Análise de inteligência e elaboração do relatório.

**EN**

The investigation follows a structured CTI workflow:

1. Campaign identification and contextualization.
2. Attack vector analysis.
3. IOC extraction and documentation.
4. Passive OSINT enrichment.
5. MITRE ATT&CK mapping.
6. Intelligence analysis and reporting.

## `06 // FONTES | SOURCES`

- [CISA — AA21-148A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa21-148a)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [VirusTotal](https://www.virustotal.com/)
- [AlienVault OTX](https://otx.alienvault.com/)
- [AbuseIPDB](https://www.abuseipdb.com/)

## `07 // AVISO LEGAL | DISCLAIMER`

**PT-BR**

Este projeto possui finalidade educacional e de pesquisa em segurança cibernética.

A investigação utiliza fontes públicas de inteligência sobre ameaças. Nenhum arquivo malicioso é executado e nenhum sistema é acessado sem autorização.

**EN**

This project is developed for educational and cybersecurity research purposes.

The investigation uses publicly available threat intelligence sources. No malicious files are executed, and no unauthorized systems are accessed.

---

<p align="center">
  <b>PH // CYBER THREAT INTELLIGENCE</b>
  <br>
  <code>STAY SHARP. KEEP INVESTIGATING.</code>
</p>
