# Rodrigo Pinheiro de Souza

**Infraestrutura de TI · DevOps · Cloud Engineering**

Curitiba, Paraná, Brasil

[Currículo](https://resume.rodrigopinheiro.dev.br/) · [LinkedIn](https://www.linkedin.com/in/rpsouza/) · [Site e artigos](https://www.rodrigopinheiro.dev.br/) · [English version](#english)

## Experiência profissional

Tenho mais de 14 anos de experiência em tecnologia e infraestrutura de TI, atuando com ambientes Linux e Windows Server, redes, Microsoft 365, Microsoft Entra ID, workloads em AWS, observabilidade, backup e automação operacional com Docker, Bash, PowerShell, Python e n8n.

- Evoluí a observabilidade multicliente de Zabbix para Prometheus, mantendo exporters on-premises, centralizando métricas em AWS EC2 e roteando alertas via Alertmanager para Microsoft Teams e e-mail com n8n.
- Recuperei e containerizei uma aplicação Django, substituí o banco gerenciado Neon por PostgreSQL em Docker, participei da migração para AWS e implementei evoluções funcionais contratadas.
- Automatizei a abertura de chamados no GLPI com n8n e Microsoft Graph, reduzindo o tempo até o início do atendimento de cerca de 24 horas para cerca de 30 minutos.
- Migrei o OCS Inventory para nuvem e desenvolvi um script PowerShell para instalação e configuração automatizada de agentes com tags.
- Preparei contas administrativas cloud-only, executei a sincronização delta final e desativei o agendador do Entra Connect para iniciar a transição de identidade para o Microsoft Entra ID.
- Atualizei o GLPI em Docker ajustando dependências PHP e Dockerfile; implantei VPN IPsec entre pfSense e Hillstone e colaborei no diagnóstico de integração pfSense/Palo Alto pelo lado pfSense.

Busco oportunidades em Infraestrutura, Cloud, DevOps e Automação.

## Tecnologias e ferramentas

**Cloud e infraestrutura**

![AWS](https://img.shields.io/badge/AWS-232F3E) ![Azure](https://img.shields.io/badge/Azure-0078D4) ![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-3050AE) ![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black) ![Windows Server](https://img.shields.io/badge/Windows%20Server-0078D4) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-007A33?logo=nginx&logoColor=white) ![pfSense](https://img.shields.io/badge/pfSense-212121?logo=pfsense&logoColor=white)

*Azure (VNet, Compute e Storage): conhecimentos adquiridos em estudos e laboratórios; em atuação profissional, experiência com Microsoft Entra ID e Microsoft 365.*

**Observabilidade**

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-9C4B08?logo=grafana&logoColor=white) ![Alertmanager](https://img.shields.io/badge/Alertmanager-B84320?logo=prometheus&logoColor=white) ![Zabbix](https://img.shields.io/badge/Zabbix-CC0000)

**Automação**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4E6244?logo=gnubash&logoColor=white) ![PowerShell](https://img.shields.io/badge/PowerShell-31549B) ![rclone](https://img.shields.io/badge/rclone-365A81?logo=rclone&logoColor=white) ![n8n](https://img.shields.io/badge/n8n-9B3650?logo=n8n&logoColor=white)

**Desenvolvimento e dados**

![Java](https://img.shields.io/badge/Java-925b26?logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-406A24?logo=springboot&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169A1?logo=postgresql&logoColor=white) ![Flutter](https://img.shields.io/badge/Flutter-1466A0?logo=flutter&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-246B50?logo=supabase&logoColor=white)

## Projetos em destaque

- [**Backup System V3**](https://github.com/rpsouza441/backup-system) — Automação de backups de dados persistentes Docker em Linux com Bash e systemd. Cria snapshots com rsync, gera arquivos comprimidos verificados com SHA-256, envia cópias via rclone e emite relatórios por e-mail.
- [**Observability Stack Docker**](https://github.com/rpsouza441/observability-stack-docker) — Template público reutilizável em Docker Compose derivado de experiência profissional, desacoplado de configurações de clientes, com Prometheus, exporters, Grafana e Alertmanager.
- [**OCS Installer**](https://github.com/rpsouza441/ocs-installer) — Artefato técnico em PowerShell desenvolvido em contexto profissional para instalar, atualizar e verificar o agente OCS Inventory no Windows, validando o instalador e preservando a configuração existente.
- [**Restic Windows Backup**](https://github.com/rpsouza441/restic-windows-backup) — Scripts PowerShell para automação de backups com Restic em Windows Server, com agendamento via Task Scheduler, política de retenção, verificação semanal e logs.

### Desenvolvimento independente

- [**Vitae Dynamic Folio**](https://github.com/rpsouza441/vitae-dynamic-folio) — Currículo SPA bilíngue em React e TypeScript servido por Nginx em Docker. Carrega conteúdo de arquivos JSON em runtime, permitindo atualizações sem rebuild.
- [**TechReport**](https://github.com/rpsouza441/TechReport) — Aplicativo Flutter em desenvolvimento (local-first com SQLite) para registrar atendimentos técnicos, capturar assinaturas e gerar relatórios em PDF, com sincronização opcional via Supabase no modo empresa.

## Certificações oficiais

| AWS Certified Cloud Practitioner (CLF-C02) | AWS Certified AI Practitioner (AIF-C01) |
| :---: | :---: |
| <img src="./assets/certifications/aws-cloud-practitioner.png" alt="AWS Certified Cloud Practitioner (CLF-C02)" width="110" height="110"> | <img src="./assets/certifications/aws-ai-practitioner.png" alt="AWS Certified AI Practitioner (AIF-C01)" width="110" height="110"> |
| [Verificar credencial](https://cp.certmetrics.com/amazon/en/public/verify/credential/351af2aa7a9247db8181f1972635ecc8) | [Verificar credencial](https://cp.certmetrics.com/amazon/en/public/verify/credential/0fee6ef091274d94a05513398540c1f7) |

## Formações complementares concluídas

- IBM DevOps and Software Engineering
- IBM Back-End Development
- Google IT Automation with Python
- AWS Cloud Solutions Architect (Coursera)
- AWS Fundamentals (Coursera)

[Todos os repositórios públicos](https://github.com/rpsouza441?tab=repositories)

---

<a name="english"></a>
<details>
<summary>English version</summary>

**IT Infrastructure · DevOps · Cloud Engineering**

Curitiba, Paraná, Brazil

[Résumé](https://resume.rodrigopinheiro.dev.br/) · [LinkedIn](https://www.linkedin.com/in/rpsouza/) · [Website and articles](https://www.rodrigopinheiro.dev.br/)

### Professional experience

I have over 14 years of experience in IT and infrastructure, working with Linux and Windows Server environments, networking, Microsoft 365, Microsoft Entra ID, AWS workloads, observability, backup, and operational automation with Docker, Bash, PowerShell, Python, and n8n.

- Evolved multi-client observability from Zabbix to Prometheus, keeping exporters on premises, centralizing metrics on AWS EC2, and routing Alertmanager alerts to Microsoft Teams and email via n8n.
- Recovered and containerized a Django application, replaced managed Neon with PostgreSQL in Docker, participated in the AWS migration, and implemented contracted functional enhancements.
- Automated GLPI ticket creation with n8n and Microsoft Graph, reducing the time to start handling requests from about 24 hours to around 30 minutes.
- Migrated OCS Inventory to the cloud and built a PowerShell script to automate agent installation and configuration with tags.
- Prepared cloud-only administrative accounts, ran the final delta sync, and disabled the Entra Connect scheduler to initiate the identity transition to Microsoft Entra ID.
- Upgraded GLPI in Docker by updating PHP dependencies and the Dockerfile; deployed an IPsec VPN between pfSense and Hillstone and contributed to pfSense/Palo Alto integration troubleshooting on the pfSense side.

I am looking for opportunities in Infrastructure, Cloud, DevOps, and Automation.

### Technologies and tools

**Cloud and infrastructure**

![AWS](https://img.shields.io/badge/AWS-232F3E) ![Azure](https://img.shields.io/badge/Azure-0078D4) ![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-3050AE) ![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black) ![Windows Server](https://img.shields.io/badge/Windows%20Server-0078D4) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-007A33?logo=nginx&logoColor=white) ![pfSense](https://img.shields.io/badge/pfSense-212121?logo=pfsense&logoColor=white)

*Azure (VNet, Compute, and Storage): knowledge acquired through studies and labs; professional experience with Microsoft Entra ID and Microsoft 365.*

**Observability**

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-9C4B08?logo=grafana&logoColor=white) ![Alertmanager](https://img.shields.io/badge/Alertmanager-B84320?logo=prometheus&logoColor=white) ![Zabbix](https://img.shields.io/badge/Zabbix-CC0000)

**Automation**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4E6244?logo=gnubash&logoColor=white) ![PowerShell](https://img.shields.io/badge/PowerShell-31549B) ![rclone](https://img.shields.io/badge/rclone-365A81?logo=rclone&logoColor=white) ![n8n](https://img.shields.io/badge/n8n-9B3650?logo=n8n&logoColor=white)

**Development and data**

![Java](https://img.shields.io/badge/Java-925b26?logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-406A24?logo=springboot&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169A1?logo=postgresql&logoColor=white) ![Flutter](https://img.shields.io/badge/Flutter-1466A0?logo=flutter&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-246B50?logo=supabase&logoColor=white)

### Featured projects

- [**Backup System V3**](https://github.com/rpsouza441/backup-system) — Automates Linux Docker persistent data backups with Bash and systemd. Creates rsync snapshots, generates SHA-256-verified compressed archives, uploads copies via rclone, and sends email reports.
- [**Observability Stack Docker**](https://github.com/rpsouza441/observability-stack-docker) — Reusable public Docker Compose template derived from professional experience, decoupled from client configurations, with Prometheus, exporters, Grafana, and Alertmanager.
- [**OCS Installer**](https://github.com/rpsouza441/ocs-installer) — PowerShell technical artifact developed in a professional context to install, upgrade, and verify the OCS Inventory agent on Windows, validating the installer and preserving existing configuration.
- [**Restic Windows Backup**](https://github.com/rpsouza441/restic-windows-backup) — PowerShell scripts to automate Restic backups on Windows Server, featuring Task Scheduler automation, retention policies, weekly verification, and logging.

#### Independent development

- [**Vitae Dynamic Folio**](https://github.com/rpsouza441/vitae-dynamic-folio) — Bilingual React and TypeScript SPA résumé served by Nginx in Docker. Loads content from JSON files at runtime so updates require no rebuild.
- [**TechReport**](https://github.com/rpsouza441/TechReport) — Flutter app in development (local-first with SQLite) for logging technical service visits, capturing signatures, and generating PDF reports, with optional Supabase sync in company mode.

### Official certifications

| AWS Certified Cloud Practitioner (CLF-C02) | AWS Certified AI Practitioner (AIF-C01) |
| :---: | :---: |
| <img src="./assets/certifications/aws-cloud-practitioner.png" alt="AWS Certified Cloud Practitioner (CLF-C02)" width="110" height="110"> | <img src="./assets/certifications/aws-ai-practitioner.png" alt="AWS Certified AI Practitioner (AIF-C01)" width="110" height="110"> |
| [Verify credential](https://cp.certmetrics.com/amazon/en/public/verify/credential/351af2aa7a9247db8181f1972635ecc8) | [Verify credential](https://cp.certmetrics.com/amazon/en/public/verify/credential/0fee6ef091274d94a05513398540c1f7) |

### Completed professional training

- IBM DevOps and Software Engineering
- IBM Back-End Development
- Google IT Automation with Python
- AWS Cloud Solutions Architect (Coursera)
- AWS Fundamentals (Coursera)

[All public repositories](https://github.com/rpsouza441?tab=repositories)

</details>
