# 🖥️ Laboratório Prático: Máquinas Virtuais no Microsoft Azure (Windows Server + IIS)

<div align="center">

![Microsoft Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Azure VMs](https://img.shields.io/badge/Servi%C3%A7o-Azure%20Virtual%20Machines-00A4EF?style=for-the-badge&logo=microsoft&logoColor=white)
![Windows Server](https://img.shields.io/badge/SO-Windows%20Server%20%2B%20IIS-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![AZ-900](https://img.shields.io/badge/Certifica%C3%A7%C3%A3o-AZ--900-5C2D91?style=for-the-badge)
![DIO](https://img.shields.io/badge/DIO-Desafio%20de%20Projeto-794BC4?style=for-the-badge)

</div>

---

## 🎯 Objetivo do Desafio

Este projeto documenta o segundo desafio prático da formação **Microsoft Azure Fundamentals (AZ-900)** na **DIO (Digital Innovation One)**, com foco na consolidação dos conhecimentos sobre **Azure Virtual Machines (VMs)**.

Neste laboratório prático, provisionamos uma **Máquina Virtual Windows Server** pelo **Portal do Azure**, configuramos suas regras de rede, realizamos acesso remoto via **RDP**, instalamos e validamos o servidor web **IIS (Internet Information Services)** e aplicamos boas práticas de **segurança, alta disponibilidade e gerenciamento de custos** (incluindo a limpeza completa dos recursos).

---

## 📑 Sumário

1. [Arquitetura Provisionada](#-arquitetura-provisionada)
2. [Pré-requisitos](#-pré-requisitos)
3. [Passo a Passo do Laboratório](#-passo-a-passo-do-laboratório)
   - [Etapa 1: Criação da Máquina Virtual no Portal do Azure](#etapa-1-criação-da-máquina-virtual-no-portal-do-azure)
   - [Etapa 2: Conexão Remota via RDP](#etapa-2-conexão-remota-via-rdp)
   - [Etapa 3: Instalação do Servidor Web IIS](#etapa-3-instalação-do-servidor-web-iis)
   - [Etapa 4: Validação no Navegador](#etapa-4-validação-no-navegador)
   - [Etapa 5: Limpeza dos Recursos (Clean Up)](#etapa-5-limpeza-dos-recursos-clean-up)
4. [Conceitos do AZ-900 Aplicados na Prática](#-conceitos-do-az-900-aplicados-na-prática)
5. [Evidências do Laboratório (`images/`)](#-evidências-do-laboratório-images)
6. [Lições Aprendidas e Boas Práticas](#-lições-aprendidas-e-boas-práticas)
7. [Checklist de Conclusão](#-checklist-de-conclusão)
8. [Referências Oficiais](#-referências-oficiais)

---

## 🏗️ Arquitetura Provisionada

Ao criar uma VM no Portal do Azure, o **Azure Resource Manager (ARM)** provisiona automaticamente um conjunto coordenado de recursos dentro do mesmo **Grupo de Recursos (Resource Group)**:

```mermaid
flowchart LR
    USER["👤 Usuário / Navegador"] -->|"RDP (TCP 3389) / HTTP (TCP 80)"| PIP["🌐 IP Público"]
    PIP --> NSG["🛡️ Network Security Group (NSG)"]
    NSG --> VNET["☁️ Virtual Network (VNet / Subnet)"]
    VNET --> NIC["🔌 Interface de Rede (NIC)"]
    NIC --> VM["🖥️ Azure VM (Windows Server + IIS)"]
    VM --> DISK["💾 Disco Gerenciado do SO"]
```

| Recurso Criado | Função na Arquitetura |
| :--- | :--- |
| **Resource Group** | Contêiner lógico que agrupa e gerencia o ciclo de vida de todos os recursos do lab. |
| **Virtual Machine (VM)** | Instância IaaS executando o sistema operacional Windows Server. |
| **OS Disk (Managed Disk)** | Armazenamento persistente que contém o sistema operacional da VM. |
| **Virtual Network (VNet) e Subnet** | Rede privada isolada onde a VM opera e se comunica. |
| **Network Interface (NIC)** | Placa de rede virtual que conecta a VM à VNet e ao IP público. |
| **Public IP Address** | Endereço IP externo para acesso via RDP (3389) e HTTP (80). |
| **Network Security Group (NSG)** | Firewall de camada de rede que filtra tráfego de entrada e saída por porta/protocolo. |

---

## ✅ Pré-requisitos

- Conta ativa no **Microsoft Azure** (Conta Gratuita, Azure for Students ou assinatura padrão).
- Acesso ao [Portal do Azure](https://portal.azure.com/).
- Cliente **RDP (Conexão de Área de Trabalho Remota)** — já nativo no Windows (`mstsc`) ou via *Windows App* no macOS/Linux.

---

## 🛠️ Passo a Passo do Laboratório

### Etapa 1: Criação da Máquina Virtual no Portal do Azure

1. Acesse o [Portal do Azure](https://portal.azure.com/) e busque por **Máquinas virtuais (Virtual machines)** na barra superior.
2. Clique em **+ Criar** → **Máquina virtual do Azure**.
3. Na aba **Básico (Basics)**, configure os parâmetros principais:

| Campo | Valor Recomendado no Lab | Observação |
| :--- | :--- | :--- |
| **Assinatura** | Sua assinatura ativa | Define o limite de cobrança e acesso. |
| **Grupo de recursos** | `rg-dio-az900-vm` *(Criar novo)* | Facilita a exclusão de todos os recursos ao final. |
| **Nome da máquina virtual** | `vm-dio-win-01` | Identificador único no grupo de recursos. |
| **Região** | `(US) East US` ou `(South America) Brazil South` | Escolha uma região com menor latência ou menor custo. |
| **Opções de disponibilidade** | Sem redundância de infraestrutura *(para lab)* | Em produção, prefira **Zonas de Disponibilidade**. |
| **Tipo de segurança** | Padrão *(ou Inicialização Confiável / Trusted Launch)* | *Trusted Launch* adiciona vTPM e Inicialização Segura. |
| **Imagem** | `Windows Server 2022 Datacenter: Azure Edition - x64 Gen2` | Imagem oficial mantida pela Microsoft. |
| **Tamanho (Size)** | `Standard_D2s_v3` *(2 vCPUs, 8 GiB)* ou `Standard_B1s` *(camada gratuita)* | Ajuste conforme orçamento e cota da assinatura. |
| **Conta de administrador** | Usuário personalizado + senha forte | Evite nomes óbvios como `admin` ou `administrator`. |
| **Portas de entrada públicas** | **Permitir portas selecionadas:** `HTTP (80)` e `RDP (3389)` | Libera o acesso remoto e a futura página web do IIS. |

4. Revise rapidamente as abas **Discos**, **Rede**, **Gerenciamento** (opcional: ative o **Desligamento automático / Auto-shutdown** para evitar custos esquecidos) e **Monitoramento**.
5. Clique em **Examinar + criar (Review + create)**, aguarde a mensagem **Validação aprovada** e clique em **Criar (Create)**.
6. Quando a implantação finalizar, clique em **Ir para o recurso (Go to resource)**.

---

### Etapa 2: Conexão Remota via RDP

1. Na página de **Visão geral (Overview)** da VM `vm-dio-win-01`, anote o **Endereço IP público** (ex.: `20.xxx.xxx.xxx`).
2. Clique em **Conectar (Connect)** → **RDP Nativo** → **Baixar arquivo RDP**.
3. Abra o arquivo `.rdp` baixado e clique em **Conectar**.
4. Insira o **nome de usuário** e a **senha** definidos na Etapa 1.
5. Aceite o aviso de certificado de segurança clicando em **Sim** para abrir a área de trabalho do Windows Server.

> [!TIP]
> **Atenção para ambientes corporativos:** Expor a porta `RDP (3389)` diretamente para a internet é aceitável apenas em laboratórios temporários. Em produção, utilize **Azure Bastion** (acesso RDP/SSH seguro pelo navegador via HTTPS, sem IP público na VM) ou **Just-In-Time (JIT) VM Access** via Microsoft Defender for Cloud.

---

### Etapa 3: Instalação do Servidor Web IIS

Dentro da sessão remota da VM Windows Server:

1. Abra o **Windows PowerShell** como **Administrador** (Menu Iniciar → clique com o botão direito em PowerShell → *Executar como administrador*).
2. Execute o comando abaixo para instalar o **IIS (Internet Information Services)** com as ferramentas de gerenciamento:

```powershell
Install-WindowsFeature -name Web-Server -IncludeManagementTools
```

3. Aguarde a conclusão da instalação. Quando o campo `Success` retornar `True`, o servidor web já estará ativo na porta **80**.
4. *(Opcional)* Personalize a página inicial para deixar a evidência do lab com a sua cara:

```powershell
Set-Content -Path "C:\inetpub\wwwroot\index.html" -Value "<h1>Azure VM funcionando com IIS - Desafio DIO AZ-900!</h1>"
```

---

### Etapa 4: Validação no Navegador

1. No navegador da sua própria máquina local, acesse:
   ```text
   http://<ENDERECO-IP-PUBLICO-DA-VM>
   ```
2. A página padrão do **IIS (Internet Information Services)** — ou sua página personalizada `index.html` — será exibida com sucesso!
3. Se a página não carregar, verifique no Portal do Azure, na aba **Rede (Networking)** da VM, se existe uma regra de entrada no **NSG** permitindo a porta **TCP 80**.

---

### Etapa 5: Limpeza dos Recursos (Clean Up)

Para evitar cobranças indesejadas na sua assinatura após concluir os testes e capturar as evidências:

1. No Portal do Azure, acesse **Grupos de recursos (Resource groups)**.
2. Selecione o grupo criado para o lab (`rg-dio-az900-vm`).
3. Clique em **Excluir grupo de recursos (Delete resource group)**, digite o nome do grupo para confirmar e clique em **Excluir**.

> [!IMPORTANT]
> **Pegadinha clássica da prova AZ-900 — `Stopped` vs. `Stopped (Deallocated)`:**
> - Se você desligar o Windows apenas por dentro do sistema operacional, a VM entra no estado **Stopped**, e os recursos de computação continuam alocados (**você continua pagando**).
> - Ao clicar em **Parar (Stop)** pelo Portal do Azure/CLI, a VM entra em **Stopped (Deallocated)** — a cobrança de computação (CPU/RAM) é interrompida, mantendo-se apenas custos residuais de armazenamento (discos) e IP público estático.
> - Excluir o **Grupo de Recursos** elimina todos os recursos associados de uma só vez, zerando totalmente os custos.

---

## 🎓 Conceitos do AZ-900 Aplicados na Prática

### 1. Modelo IaaS e Responsabilidade Compartilhada
As **Azure Virtual Machines** são um serviço de **IaaS (Infraestrutura como Serviço)**:
- **Microsoft gerencia:** datacenter físico, rede física, servidores físicos e camada de virtualização (hypervisor).
- **Você (cliente) gerencia:** sistema operacional (atualizações/patches do Windows), configuração do IIS, regras de firewall/NSG, aplicativos e dados.

### 2. Opções de Alta Disponibilidade e Escalabilidade para VMs

| Recurso | Como protege / escala | Quando usar |
| :--- | :--- | :--- |
| **Availability Sets** *(Conjuntos de Disponibilidade)* | Distribui VMs entre **Fault Domains** (falhas de hardware/energia) e **Update Domains** (manutenções planejadas) no mesmo datacenter. | Proteção contra falhas de rack e reinicializações planejadas. |
| **Availability Zones** *(Zonas de Disponibilidade)* | Distribui VMs em **datacenters fisicamente separados** na mesma região (SLA de 99,99%). | Proteção contra queda completa de um datacenter. |
| **VM Scale Sets (VMSS)** | Cria e escala horizontalmente grupos de VMs idênticas de forma automática conforme CPU/demanda. | Aplicações que precisam de elasticidade e balanceamento de carga. |

### 3. Famílias Comuns de Tamanhos de VM
- **Série B (Burstable):** Econômicas, ideais para labs, desenvolvimento e cargas intermitentes (ex.: `B1s`, `B2s`).
- **Série D (Uso Geral):** Equilíbrio entre CPU e memória para a maioria das aplicações empresariais (ex.: `D2s_v3`).
- **Série F (Otimizada para Computação):** Alta proporção de CPU para processamento intenso.
- **Série E / M (Otimizada para Memória):** Bancos de dados em memória e grandes volumes de cache.
- **Série N (GPU):** Inteligência Artificial, Deep Learning e renderização gráfica.

### 4. Boas Práticas de Otimização de Custos em VMs
- **Auto-shutdown:** Configurar desligamento automático diário em ambientes de estudo/desenvolvimento.
- **Reserved VM Instances / Savings Plans:** Compromissos de 1 ou 3 anos com descontos significativos para cargas previsíveis.
- **Azure Hybrid Benefit:** Reutilizar licenças existentes do Windows Server / SQL Server com Software Assurance.
- **Azure Spot VMs:** Aproveitar capacidade ociosa do Azure com grandes descontos para cargas tolerantes a interrupções.

---

## 📸 Evidências do Laboratório (`images/`)

A pasta [`images/`](./images/) está organizada para armazenar as capturas de tela de cada etapa executada no Portal do Azure.

| # | Etapa Documentada | Arquivo Esperado |
| :-: | :--- | :--- |
| 01 | Criação da VM (aba Básico / Validação aprovada) | `images/01-criacao-vm.png` |
| 02 | Visão geral da VM em execução e IP Público | `images/02-visao-geral-vm.png` |
| 03 | Instalação do IIS via PowerShell no Windows Server | `images/03-instalacao-iis.png` |
| 04 | Página web do IIS acessível pelo IP público no navegador | `images/04-validacao-navegador.png` |
| 05 | Exclusão do Grupo de Recursos (Clean Up) | `images/05-limpeza-recursos.png` |

<!--
Após salvar suas capturas de tela na pasta images/, basta remover este bloco de comentário para exibi-las automaticamente no GitHub:

### 1. Criação da VM no Portal do Azure
![Criação da VM](./images/01-criacao-vm.png)

### 2. Visão Geral da VM e IP Público
![Visão Geral da VM](./images/02-visao-geral-vm.png)

### 3. Instalação do IIS via PowerShell
![Instalação do IIS](./images/03-instalacao-iis.png)

### 4. Validação no Navegador
![Validação no Navegador](./images/04-validacao-navegador.png)

### 5. Limpeza de Recursos
![Limpeza de Recursos](./images/05-limpeza-recursos.png)
-->

---

## 💡 Lições Aprendidas e Boas Práticas

- **Organização por Resource Groups:** Agrupar todos os componentes do laboratório em um único Grupo de Recursos simplifica o gerenciamento e garante uma limpeza segura sem deixar discos ou IPs órfãos gerando cobrança.
- **Segurança em camadas (NSG):** Liberar apenas as portas estritamente necessárias (`80` e `3389` durante o lab) e conhecer alternativas corporativas como **Azure Bastion**.
- **Automação com PowerShell:** Instalar papéis do Windows Server via linha de comando (`Install-WindowsFeature`) é mais rápido, repetível e menos sujeito a erros do que cliques manuais.
- **Controle financeiro consciente:** Sempre verificar se a VM está **Stopped (Deallocated)** ou excluída ao finalizar estudos práticos.

---

## 📋 Checklist de Conclusão

- [x] Estudar os fundamentos de Azure Virtual Machines e IaaS
- [x] Documentar a arquitetura, criação, acesso RDP, instalação do IIS e limpeza de recursos
- [x] Estruturar o repositório com documentação técnica em Markdown e pasta `images/`
- [ ] Adicionar as capturas de tela do Portal do Azure na pasta [`images/`](./images/)
- [ ] Subir o projeto para o GitHub e entregar o link na plataforma da DIO 🚀

---

## 📚 Referências Oficiais

### Documentação Microsoft Azure
- [Início Rápido: Criar uma máquina virtual do Windows no Portal do Azure](https://learn.microsoft.com/pt-br/azure/virtual-machines/windows/quick-create-portal)
- [Visão geral das Máquinas Virtuais do Windows no Azure](https://learn.microsoft.com/pt-br/azure/virtual-machines/windows/overview)
- [Opções de disponibilidade para Máquinas Virtuais do Azure](https://learn.microsoft.com/pt-br/azure/virtual-machines/availability)
- [Guia de Estudo Oficial — Exame AZ-900](https://learn.microsoft.com/pt-br/credentials/certifications/resources/study-guides/az-900)

### Materiais Complementares de Git e GitHub
- [DIO — GitHub Quick Start](https://github.com/digitalinnovationone/github-quickstart)
- [GitBook — Formação Fundamentos GitHub](https://aline-antunes.gitbook.io/formacao-fundamentos-github)
- [Documentação Oficial do GitHub](https://docs.github.com/)
- [Guia de Sintaxe Markdown no GitHub](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

---

<div align="center">

Desenvolvido como parte da trilha de estudos **Microsoft Azure Fundamentals (AZ-900)** na **DIO** 💙

</div>
