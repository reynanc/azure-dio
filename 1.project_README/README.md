# ☁️ Microsoft Azure Fundamentals (AZ-900) — Resumo Completo do Lab DIO

<div align="center">

![Microsoft Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![AZ-900](https://img.shields.io/badge/Certifica%C3%A7%C3%A3o-AZ--900-00A4EF?style=for-the-badge&logo=microsoft&logoColor=white)
![DIO](https://img.shields.io/badge/DIO-Desafio%20de%20Projeto-794BC4?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Em%20Estudo%20%2F%20Revis%C3%A3o-success?style=for-the-badge)

</div>

---

## 🎯 Sobre Este Repositório

Este repositório foi desenvolvido como entrega do **Desafio de Projeto da DIO (Digital Innovation One)** com o objetivo de consolidar, estruturar e documentar os principais conceitos cobrados na certificação **Microsoft Certified: Azure Fundamentals (AZ-900)**.

O conteúdo está organizado conforme os **3 domínios oficiais do exame**, reunindo tabelas comparativas, diagramas visuais, boas práticas de arquitetura em nuvem e um guia rápido de revisão (*cheat sheet*) para a prova.

### 📊 Estrutura Oficial do Exame AZ-900

| Domínio do Exame | Peso na Prova | Foco Principal |
| :--- | :---: | :--- |
| **1. Conceitos de Nuvem** | **25 – 30%** | Responsabilidade compartilhada, modelos de nuvem, CapEx vs. OpEx, IaaS/PaaS/SaaS |
| **2. Arquitetura e Serviços do Azure** | **35 – 40%** | Regiões, Zonas, Computação, Redes, Armazenamento, Microsoft Entra ID e Segurança |
| **3. Gerenciamento e Governança do Azure** | **30 – 35%** | Custos, RBAC, Azure Policy, Resource Locks, IaC (ARM/Bicep) e Monitoramento |

---

## 📑 Sumário

1. [Pilar 1: Conceitos de Nuvem (25–30%)](#-pilar-1-conceitos-de-nuvem-2530)
2. [Pilar 2: Arquitetura e Serviços do Azure (35–40%)](#-pilar-2-arquitetura-e-serviços-do-azure-3540)
3. [Pilar 3: Gerenciamento e Governança do Azure (30–35%)](#-pilar-3-gerenciamento-e-governança-do-azure-3035)
4. [Cheat Sheet: Guia Rápido para a Prova](#-cheat-sheet-guia-rápido-para-a-prova)
5. [Checklist de Preparação](#-checklist-de-preparação)
6. [Referências Oficiais](#-referências-oficiais)

---

## 🌐 Pilar 1: Conceitos de Nuvem (25–30%)

A **computação em nuvem** é a entrega de serviços de computação — servidores, armazenamento, bancos de dados, redes, software e análise — pela internet, oferecendo inovação mais rápida, recursos flexíveis e economia de escala.

### 🤝 Modelo de Responsabilidade Compartilhada

Na nuvem, a segurança e a operação são divididas entre o **provedor de nuvem (Microsoft)** e o **cliente**. Quanto maior o nível de abstração (On-Premises → IaaS → PaaS → SaaS), maior a responsabilidade da Microsoft.

| Camada de Responsabilidade | On-Premises | IaaS | PaaS | SaaS |
| :--- | :---: | :---: | :---: | :---: |
| **Informações e dados** | Cliente | Cliente | Cliente | Cliente |
| **Dispositivos (móveis e PCs)** | Cliente | Cliente | Cliente | Cliente |
| **Contas e identidades** | Cliente | Cliente | Cliente | Cliente |
| **Infraestrutura de identidade e diretório** | Cliente | Cliente | Compartilhada | Microsoft |
| **Aplicativos** | Cliente | Cliente | Compartilhada | Microsoft |
| **Controles de rede** | Cliente | Cliente | Compartilhada | Microsoft |
| **Sistema operacional** | Cliente | Cliente | Microsoft | Microsoft |
| **Hosts físicos** | Cliente | Microsoft | Microsoft | Microsoft |
| **Rede física** | Cliente | Microsoft | Microsoft | Microsoft |
| **Datacenter físico** | Cliente | Microsoft | Microsoft | Microsoft |

> [!IMPORTANT]
> **Regra de ouro da prova:** Independentemente do modelo de nuvem (IaaS, PaaS ou SaaS), o **cliente é sempre responsável** por **dados**, **dispositivos finais**, **contas** e **identidades**. Já o **datacenter físico**, a **rede física** e os **hosts físicos** são sempre responsabilidade da **Microsoft** na nuvem.

### ☁️ Modelos de Implantação em Nuvem

| Modelo | Descrição | Principais Vantagens | Caso de Uso Comum |
| :--- | :--- | :--- | :--- |
| **Nuvem Pública** | Recursos operados por um provedor externo (ex.: Microsoft Azure) e compartilhados com segurança entre clientes. | Sem investimento inicial (CapEx), alta agilidade e escalabilidade global. | Aplicações web, startups, ambientes de desenvolvimento e produção. |
| **Nuvem Privada** | Infraestrutura dedicada a uma única organização (no datacenter próprio ou hospedada). | Controle total sobre hardware, segurança e conformidade rigorosa. | Setores altamente regulados e sistemas legados específicos. |
| **Nuvem Híbrida** | Combinação integrada entre nuvem pública e privada/on-premises. | Flexibilidade para manter dados sensíveis localmente e escalar cargas na nuvem. | Migração gradual e picos de demanda (*cloud bursting*). |
| **Multinuvem** | Uso simultâneo de múltiplos provedores de nuvem pública (ex.: Azure + AWS/GCP). | Redução de dependência de fornecedor e uso dos melhores serviços de cada nuvem. | Gerenciamento centralizado com **Azure Arc**. |

### 💰 Modelo Baseado em Consumo: CapEx vs. OpEx

| Critério | CapEx (Despesa de Capital) | OpEx (Despesa Operacional) |
| :--- | :--- | :--- |
| **Como funciona** | Compra antecipada de infraestrutura física (servidores, racks, licenças). | Pagamento sob demanda (*pay-as-you-go*) conforme o consumo real. |
| **Previsibilidade de uso** | Exige estimar capacidade futura (risco de super ou subdimensionamento). | Paga apenas pelo que usa; recursos ociosos podem ser desligados. |
| **Exemplo típico** | Montar um datacenter local próprio. | Consumir serviços no Microsoft Azure. |

### ⚡ Benefícios Essenciais da Nuvem

- **Alta Disponibilidade:** Mantém aplicações no ar continuamente, apoiada por **SLAs** (Acordos de Nível de Serviço).
- **Escalabilidade:** Capacidade de ajustar recursos conforme a demanda:
  - *Escalabilidade Vertical (Scale Up/Down):* Aumentar ou reduzir CPU/RAM de uma mesma máquina.
  - *Escalabilidade Horizontal (Scale Out/In):* Adicionar ou remover instâncias/máquinas.
- **Elasticidade:** Capacidade de escalar recursos **automaticamente** (para cima ou para baixo) conforme a carga varia.
- **Confiabilidade:** Capacidade de se recuperar rapidamente de falhas e continuar operando.
- **Previsibilidade:** Previsibilidade de **desempenho** (escalonamento automático, balanceamento de carga) e de **custos** (ferramentas de estimativa e monitoramento).
- **Segurança, Governança e Gerenciabilidade:** Padrões centralizados, políticas automatizadas e gestão simplificada na nuvem.

### 🧩 Tipos de Serviços em Nuvem (IaaS, PaaS, SaaS e Serverless)

| Tipo | O que você gerencia | O que a Microsoft gerencia | Exemplos no Azure / Microsoft |
| :--- | :--- | :--- | :--- |
| **IaaS** *(Infraestrutura como Serviço)* | SO, middleware, runtime, dados e aplicações | Hardware físico, virtualização, rede e datacenter | **Azure Virtual Machines**, Virtual Networks, Azure Storage |
| **PaaS** *(Plataforma como Serviço)* | Aplicações e dados | Infraestrutura, SO, patches e runtime | **Azure App Service**, Azure SQL Database, Azure Functions |
| **SaaS** *(Software como Serviço)* | Configuração de usuários, acessos e dados | Todo o software e a infraestrutura subjacente | **Microsoft 365**, Microsoft Teams, Dynamics 365 |
| **Serverless** *(Computação sem servidor)* | Apenas o código/lógica orientada a eventos | Provisionamento, escala automática e infraestrutura | **Azure Functions**, Azure Logic Apps |

> [!TIP]
> **Na prova:** Precisa de controle total sobre o sistema operacional ou migração *lift-and-shift*? → **IaaS**. Quer focar só no código sem gerenciar patches do SO? → **PaaS**. Quer software pronto para usuários finais? → **SaaS**.

---

## 🏗️ Pilar 2: Arquitetura e Serviços do Azure (35–40%)

### 🌍 Infraestrutura Física e Hierarquia Lógica

- **Região (Region):** Área geográfica contendo um ou mais datacenters conectados por rede de baixíssima latência (ex.: *Brazil South*, *East US*).
- **Zonas de Disponibilidade (Availability Zones - AZ):** Datacenters fisicamente separados dentro de uma mesma região, cada um com energia, resfriamento e rede independentes (mínimo de 3 AZs nas regiões compatíveis). Protegem contra **falhas de datacenter**.
- **Pares de Regiões (Region Pairs):** Regiões pareadas (geralmente a pelo menos 480 km de distância dentro da mesma geografia) para replicação de dados, atualizações sequenciais e recuperação de desastres em larga escala.
- **Regiões Soberanas:** Instâncias isoladas para fins governamentais/regulatórios (ex.: *Azure Government* nos EUA e *Azure China*).

```mermaid
flowchart TD
    T["🏢 Tenant do Microsoft Entra ID"] --> MG["📂 Grupos de Gerenciamento (Management Groups) — até 6 níveis"]
    MG --> SUB["💳 Assinaturas (Subscriptions) — limite de cobrança e acesso"]
    SUB --> RG["📦 Grupos de Recursos (Resource Groups) — ciclo de vida"]
    RG --> R1["🖥️ Virtual Machine"]
    RG --> R2["💾 Storage Account"]
    RG --> R3["🌐 Virtual Network"]
```

> [!NOTE]
> - Todo recurso do Azure deve pertencer a **exatamente um Grupo de Recursos**.
> - Grupos de Recursos **não podem ser aninhados** (não existe um RG dentro de outro RG).
> - Um Grupo de Recursos pode conter recursos localizados em **regiões diferentes**; a região do RG define apenas onde seus **metadados** são armazenados.
> - Políticas (Azure Policy) e permissões (RBAC) aplicadas em níveis superiores são **herdadas** pelos níveis inferiores.

---

### 💻 Serviços de Computação

| Serviço | Categoria | Quando utilizar |
| :--- | :--- | :--- |
| **Azure Virtual Machines (VMs)** | IaaS | Controle completo do SO, softwares personalizados e migrações *lift-and-shift*. |
| **VM Scale Sets (VMSS)** | IaaS | Criar e gerenciar automaticamente grupos de VMs idênticas com balanceamento de carga. |
| **Availability Sets** | IaaS | Distribuir VMs entre **Update Domains** (manutenção planejada) e **Fault Domains** (falhas de hardware/energia) no mesmo datacenter. |
| **Azure Virtual Desktop (AVD)** | PaaS/VDI | Virtualização de desktops Windows e aplicativos na nuvem com acesso de qualquer lugar. |
| **Azure Container Instances (ACI)** | PaaS / Serverless | Executar contêineres isolados rapidamente, sem gerenciar VMs ou orquestradores complexos. |
| **Azure Kubernetes Service (AKS)** | PaaS | Orquestração completa de contêineres em escala com Kubernetes gerenciado. |
| **Azure App Service** | PaaS | Hospedar aplicações web, APIs REST e backends móveis com escalonamento e CI/CD integrados. |
| **Azure Functions** | Serverless | Executar trechos de código orientados a eventos (HTTP, timer, filas) pagando apenas pela execução. |

---

### 🌐 Serviços de Rede

- **Azure Virtual Network (VNet):** Rede privada isolada no Azure para comunicação segura entre recursos, internet e redes locais. Dividida em **Subnets**.
- **VNet Peering:** Conecta duas VNets diretamente pelo backbone privado da Microsoft (mesma região ou globalmente).
- **Azure VPN Gateway:** Conexão criptografada *site-to-site* ou *point-to-site* entre sua rede local e o Azure através da **internet pública**.
- **Azure ExpressRoute:** Conexão **privada e dedicada** (não passa pela internet pública) entre o datacenter on-premises e o Azure, oferecendo maior largura de banda, confiabilidade e menor latência.
- **Azure DNS:** Serviço de hospedagem para domínios DNS usando a infraestrutura global do Azure (não vende registro de domínios, apenas hospeda e resolve zonas DNS).
- **Network Security Group (NSG):** Filtra tráfego de entrada e saída em subnets ou placas de rede (NICs) com base em IP, porta e protocolo.

---

### 💾 Serviços de Armazenamento (Azure Storage)

Uma **Storage Account** fornece um namespace único globalmente (acessível via HTTP/HTTPS) para armazenar dados nos seguintes serviços:

- **Azure Blobs:** Armazenamento de objetos massivamente escalável para dados não estruturados (imagens, vídeos, backups, logs).
- **Azure Files:** Compartilhamentos de arquivos gerenciados na nuvem acessíveis via protocolos **SMB** e **NFS**.
- **Azure Queues:** Armazenamento de mensagens para comunicação assíncrona entre componentes de aplicações.
- **Azure Tables:** Armazenamento NoSQL estruturado no formato chave-valor.
- **Azure Disks:** Armazenamento em bloco de alto desempenho para VMs do Azure.

#### 🌡️ Camadas de Acesso do Azure Blob Storage

| Camada (Tier) | Custo de Armazenamento | Custo de Acesso | Retenção Mínima | Ideal Para |
| :--- | :---: | :---: | :---: | :--- |
| **Hot (Quente)** | Mais alto | Mais baixo | Nenhuma | Dados acessados ou modificados com frequência. |
| **Cool (Esporádico)** | Médio | Médio | 30 dias | Backups de curto prazo e dados pouco acessados. |
| **Cold (Frio)** | Baixo | Alto | 90 dias | Dados raramente acessados que ainda precisam de leitura imediata. |
| **Archive (Arquivo)** | Mais baixo | Mais alto | 180 dias | Conformidade/arquivamento de longo prazo (**offline** — exige **reidratação** que pode levar horas). |

#### 🛡️ Opções de Redundância de Armazenamento

| Redundância | Escopo de Proteção | Cópias | Durabilidade (Anual) |
| :--- | :--- | :---: | :---: |
| **LRS** *(Locally Redundant)* | 1 datacenter na região primária | 3 | 11 noves (`99,999999999%`) |
| **ZRS** *(Zone-Redundant)* | 3 Zonas de Disponibilidade na região primária | 3 | 12 noves (`99,9999999999%`) |
| **GRS** *(Geo-Redundant)* | LRS na região primária + LRS assíncrono na região pareada | 6 | 16 noves (`99,99999999999999%`) |
| **GZRS** *(Geo-Zone-Redundant)* | ZRS na região primária + LRS assíncrono na região pareada | 6 | 16 noves (`99,99999999999999%`) |

> [!TIP]
> As variantes **RA-GRS** e **RA-GZRS** (*Read-Access*) permitem acesso somente leitura aos dados na região secundária mesmo quando não há failover ativo.

#### 🚚 Ferramentas de Migração e Movimentação de Dados

- **Azure Migrate:** Hub unificado para avaliar e migrar servidores, bancos de dados e apps locais para o Azure.
- **Azure Data Box:** Dispositivo físico enviado pela Microsoft para transferir grandes volumes de dados offline (até ~80 TB por unidade padrão) quando a rede é limitada.
- **AzCopy:** Utilitário de linha de comando para copiar blobs/arquivos em alta performance.
- **Azure Storage Explorer:** Aplicativo gráfico multiplataforma para gerenciar dados no Azure Storage.
- **Azure File Sync:** Sincroniza e armazena em cache compartilhamentos do Azure Files em servidores Windows locais.

---

### 🔐 Identidade, Acesso e Segurança

#### 🆔 Microsoft Entra ID (antigo Azure Active Directory)
Serviço de gerenciamento de identidade e acesso baseado em nuvem da Microsoft:
- **Autenticação vs. Autorização:** *Autenticação* comprova **quem você é** (identidade); *Autorização* define **o que você pode acessar** (permissões).
- **SSO (Single Sign-On):** Um único login dá acesso a múltiplos aplicativos.
- **MFA (Autenticação Multifator):** Exige duas ou mais formas de verificação (algo que você sabe + algo que você tem + algo que você é).
- **Acesso Condicional (Conditional Access):** Avalia sinais (usuário, localização, dispositivo, risco) para permitir, bloquear ou exigir MFA.
- **Passwordless:** Login sem senha usando Windows Hello for Business, Microsoft Authenticator ou chaves FIDO2.
- **Microsoft Entra Domain Services:** Fornece serviços de domínio gerenciados (ingresso em domínio, GPO, LDAP, Kerberos/NTLM) sem gerenciar controladores de domínio manualmente.

#### 🛡️ Modelo Zero Trust & Defesa em Profundidade

Os **3 princípios do Zero Trust**:
1. **Verificar explicitamente** (sempre autenticar e autorizar com base em todos os sinais disponíveis).
2. **Usar acesso com privilégios mínimos** (*Least Privilege*, com *Just-In-Time* e *Just-Enough-Access*).
3. **Assumir violação** (segmentar acessos, criptografar ponta a ponta e monitorar continuamente).

A **Defesa em Profundidade (Defense in Depth)** aplica segurança em múltiplas camadas concêntricas para que, se uma camada falhar, a próxima proteja o ambiente:

```mermaid
flowchart LR
    L1["1. Segurança Física"] --> L2["2. Identidade e Acesso"]
    L2 --> L3["3. Perímetro (DDoS / Firewall)"]
    L3 --> L4["4. Rede (NSG / Segmentação)"]
    L4 --> L5["5. Computação (VMs / Patches)"]
    L5 --> L6["6. Aplicativo"]
    L6 --> L7["7. Dados (Criptografia)"]
```

#### 🔍 Ferramentas Nativas de Segurança
- **Microsoft Defender for Cloud:** Gerenciamento de postura de segurança (CSPM) com **Secure Score** e proteção contra ameaças para cargas de trabalho no Azure, on-premises e multinuvem.
- **Microsoft Sentinel:** Solução nativa de **SIEM** (coleta e análise de alertas) e **SOAR** (resposta automatizada a incidentes) em nuvem.

---

## ⚙️ Pilar 3: Gerenciamento e Governança do Azure (30–35%)

### 💵 Gerenciamento de Custos

**Fatores que influenciam os custos no Azure:** tipo e tamanho do recurso, consumo/tempo de uso, região, camada de serviço, manutenção e **largura de banda** (tráfego de entrada/*ingress* geralmente é gratuito; tráfego de saída/*egress* costuma ser cobrado).

| Ferramenta | Finalidade |
| :--- | :--- |
| **Azure Pricing Calculator** | Estimar o custo mensal de novos recursos que você planeja provisionar no Azure. |
| **TCO Calculator** *(Total Cost of Ownership)* | Comparar o custo de manter uma infraestrutura **on-premises** versus migrar para o Azure. |
| **Microsoft Cost Management** | Analisar gastos reais, criar **orçamentos (Budgets)**, configurar alertas de custo e identificar economias. |
| **Tags (Marcas)** | Pares `chave:valor` (ex.: `Departamento:Financeiro`) usados para organizar recursos e ratear custos (*chargeback*). **Não são herdadas automaticamente** do RG (a menos que configuradas via Azure Policy). |
| **Reservas e Savings Plans** | Compromissos de 1 ou 3 anos que oferecem descontos expressivos para cargas previsíveis. |

---

### 🏛️ Governança, Conformidade e Controle

| Recurso | O que faz | Diferença-chave na prova |
| :--- | :--- | :--- |
| **Azure RBAC** *(Role-Based Access Control)* | Define **quem** pode fazer **o quê** em qual **escopo** (ex.: *Owner*, *Contributor*, *Reader*). | Foco em **ações de usuários/identidades**. |
| **Azure Policy** | Avalia e impõe regras de conformidade nos recursos (ex.: restringir regiões permitidas ou exigir tags). | Foco nas **propriedades e conformidade dos recursos**. |
| **Resource Locks** | Impede exclusão ou modificação acidental de recursos: `CanNotDelete` (lê e edita, não exclui) ou `ReadOnly` (apenas leitura). | Sobrepõe até permissões de *Owner* até que o bloqueio seja removido. |
| **Microsoft Purview** | Governança de dados, catálogo de dados, prevenção contra perda de dados (DLP) e conformidade. | Foco em **governança de dados e risco/compliance**. |
| **Service Trust Portal** | Portal com relatórios de auditoria independentes, certificações (ISO, SOC, GDPR) e documentação de conformidade da Microsoft. | Onde baixar relatórios de auditoria e compliance. |

---

### 🛠️ Ferramentas de Gerenciamento e Implantação

- **Azure Portal:** Interface web gráfica intuitiva para criar, configurar e monitorar recursos.
- **Azure CLI:** Interface de linha de comando multiplataforma (Bash/Linux/macOS/Windows) baseada em comandos `az`.
- **Azure PowerShell:** Módulo de cmdlets voltado para automação em PowerShell (`Az`).
- **Azure Cloud Shell:** Terminal baseado em navegador já autenticado, com Azure CLI e PowerShell pré-instalados.
- **Azure Arc:** Estende o plano de controle do Azure (Policy, Monitor, Defender, RBAC) para servidores locais, clusters Kubernetes e ambientes **multinuvem**.
- **Infraestrutura como Código (IaC):**
  - **ARM Templates:** Arquivos declarativos em **JSON** nativos do Azure Resource Manager.
  - **Bicep:** Linguagem declarativa mais limpa e concisa que compila diretamente para ARM Templates.

---

### 📈 Monitoramento e Saúde do Ambiente

| Ferramenta | Papel Principal |
| :--- | :--- |
| **Azure Advisor** | Consultor gratuito que analisa seus recursos e gera recomendações práticas em **5 pilares**: Confiabilidade, Segurança, Excelência Operacional, Desempenho e Otimização de Custos. |
| **Azure Service Health** | Conjunto de 3 visões: **Azure Status** (visão global pública), **Service Health** (incidentes e manutenções nos serviços/regiões que você usa) e **Resource Health** (saúde individual de um recurso específico). |
| **Azure Monitor** | Plataforma completa de telemetria (métricas e logs), reunindo **Log Analytics** (consultas KQL), **Application Insights** (APM de aplicações) e **Alertas** automatizados. |

---

## 🧠 Cheat Sheet: Guia Rápido para a Prova

| Se a questão mencionar... | Pense imediatamente em... |
| :--- | :--- |
| Comparar custos do datacenter local vs. Azure | **TCO Calculator** |
| Estimar custo de uma nova arquitetura no Azure | **Azure Pricing Calculator** |
| Impedir que qualquer usuário (até Owner) delete uma VM/BD | **Resource Lock (`CanNotDelete`)** |
| Impedir criação de recursos fora da região *Brazil South* | **Azure Policy** |
| Dar permissão de leitura a um analista em um Resource Group | **Azure RBAC (`Reader`)** |
| Gerenciar servidores locais e AWS a partir do Azure | **Azure Arc** |
| Conexão privada dedicada sem passar pela internet pública | **Azure ExpressRoute** |
| Conexão criptografada pela internet pública | **Azure VPN Gateway** |
| Proteger contra falha de um datacenter inteiro na mesma região | **Availability Zones (Zonas de Disponibilidade)** |
| Menor custo possível de armazenamento para dados raramente usados (aceitando horas para leitura) | **Blob Storage — Archive Tier** |
| Recomendações gratuitas de economia, segurança e desempenho | **Azure Advisor** |
| Saber se uma falha global ou regional do Azure está afetando seus serviços | **Azure Service Health** |
| Coletar logs, métricas e monitorar performance de código (APM) | **Azure Monitor** & **Application Insights** |
| Linguagem declarativa mais simples que JSON para IaC no Azure | **Bicep** |

---

## ✅ Checklist de Preparação

- [x] Revisar os conceitos fundamentais de nuvem (Pilar 1)
- [x] Estudar arquitetura, redes, armazenamento e identidade no Azure (Pilar 2)
- [x] Dominar governança, custos, IaC e monitoramento (Pilar 3)
- [ ] Praticar laboratórios no Portal do Azure / Microsoft Learn Sandbox
- [ ] Realizar o simulado oficial gratuito (*Practice Assessment*) no Microsoft Learn
- [ ] Agendar e conquistar a certificação **AZ-900** 🚀

---

## 📚 Referências Oficiais

- [Microsoft Learn — Roteiro de Aprendizagem AZ-900](https://learn.microsoft.com/pt-br/credentials/certifications/azure-fundamentals/)
- [Guia de Estudo Oficial do Exame AZ-900](https://learn.microsoft.com/pt-br/credentials/certifications/resources/study-guides/az-900)
- [Calculadora de Preços do Azure](https://azure.microsoft.com/pt-br/pricing/calculator/)
- [Documentação do Microsoft Azure](https://learn.microsoft.com/pt-br/azure/)
- [DIO — Digital Innovation One](https://www.dio.me/)

---

<div align="center">

Feito com dedicação durante os estudos para a certificação **Microsoft Azure Fundamentals (AZ-900)** na **DIO** 💙

</div>
