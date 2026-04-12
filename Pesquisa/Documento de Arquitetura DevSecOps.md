#  Documento de Arquitetura DevSecOps: Smart Contracts

## Índice
- [1. Introdução e Objetivos](#1-introdução-e-objetivos)
    - [1.1. Visão Geral do Ecossistema](#11-visão-geral-do-ecossistema)
    - [1.2. Objetivos de Segurança](#12-objetivos-de-segurança)
    - [1.3. Papéis e Responsabilidades](#13-papéis-e-responsabilidades-matriz-raci)
- [2. Topologia do Pipeline](#2-topologia-do-pipeline-o-fluxo-de-valor)
    - [2.1. Fluxo "Shift-Left": Do Commit ao Deploy](#21-fluxo-shift-left-do-commit-ao-deploy)
    - [2.2. Comparativo de Estratégias de Validação](#22-comparativo-de-estratégias-de-validação)
    - [2.2.1. Versão A: Fluxo Linear Clássico](#221-versão-a-fluxo-linear-clássico-staging-púbico)
    - [2.2.2. Versão B: Fluxo Otimizado DevSecOps](#222-versão-b-fluxo-otimizado-devsecops-pre-deploy-forking)
    - [2.2. Ambientes de Execução](#22-ambientes-de-execução)
- [3. Stack de Ferramentas de Segurança](#3-stack-de-ferramentas-de-segurança)
    - [3.1. Análise Estática (SAST): Slither, Mythril sob demanda e ferramentas em avaliação](#31-análise-estática-sast-slither-mythril-sob-demanda-e-ferramentas-em-avaliação)
    - [3.2. Análise de Dependências (SCA) e SBOM: Trivy](#32-análise-de-dependências-sca-e-sbom-trivy)
    - [3.3. Análise Dinâmica (DAST) e Fuzzing](#33-análise-dinâmica-dast-e-fuzzing-foundry--echidna)
    - [3.4. Análise de Bytecode via Deep Learning](#34-análise-de-bytecode-via-deep-learning)
- [4. Governança e Compliance](#4-governança-e-compliance)
    - [4.1. Definição de Security Gates](#41-definição-de-security-gates-critérios-de-falha)
    - [4.2. Gestão de Segredos e Chaves](#42-gestão-de-segredos-e-chaves-hsm-e-pkcs11)
    - [4.3. Auditoria Imutável On-Chain](#43-auditoria-imutável-on-chain)
    - [4.4. Conformidade com Normas Internacionais](#44-conformidade-com-normas-internacionais)
- [5. Auditoria e Imutabilidade](#5-auditoria-e-imutabilidade)
    - [5.1. Registro de Evidências On-Chain](#51-registro-de-evidências-on-chain)
    - [5.2. Estrutura do Smart Contract de Auditoria](#52-estrutura-do-smart-contract-de-auditoria-devsecopsloggersol)
    - [5.3. Integração via Webhooks e Daemon Services](#53-integração-via-webhooks-e-daemon-services)
    - [5.4. Consulta e Verificabilidade por Stakeholders](#54-consulta-e-verificabilidade-por-stakeholders)
- [6. Plano de Resposta a Incidentes (Pós-Deploy)](#6-plano-de-resposta-a-incidentes-pós-deploy)
    - [6.1. Monitoramento On-Chain em Tempo Real](#61-monitoramento-on-chain-em-tempo-real)
    - [6.2. Estratégias de Emergência e Resiliência](#62-estratégias-de-emergência-e-resiliência)
    - [6.3. Governança de Chaves no Incidente](#63-governança-de-chaves-no-incidente)
- [Bibliografia de Referência](#bibliografia-de-referência)


## 1. Introdução e Objetivos

### 1.1. Visão Geral do Ecossistema
O desenvolvimento de Smart Contracts na rede Ethereum, utilizando a linguagem **Solidity**, introduz desafios únicos de engenharia de software devido à natureza imutável da blockchain \[[3](#ref-3)\]\[[11](#ref-11)\]. Diferente de aplicações tradicionais onde patches podem ser aplicados pós-deploy, uma vulnerabilidade em um contrato inteligente implantado é permanente e frequentemente resulta em perdas financeiras catastróficas e irreversíveis \[[3](#ref-3)\]\[[12](#ref-12)\].

Esta arquitetura propõe a transição do modelo DevOps convencional para um framework **DevSecOps "Shift-Left"**, onde a segurança é integrada desde a fase de codificação até o monitoramento on-chain \[[3](#ref-3)\]\[[6](#ref-6)\]. O ecossistema baseia-se no framework **Foundry** para ambiente de desenvolvimento local, orquestrado via **Jenkins**, utilizando containers **Docker** para garantir a reprodutibilidade dos scanners de segurança \[[13](#ref-13)\]\[[W1](#ref-W1)\].

### 1.2. Objetivos de Segurança
O objetivo primordial desta arquitetura é estabelecer "Security Gates" (portões de segurança) automatizados que impeçam a promoção de código inseguro entre ambientes \[[5](#ref-5)\]\[[8](#ref-8)\]. Os objetivos específicos incluem:

*   **Prevenção de Vulnerabilidades Críticas:** Bloquear automaticamente qualquer build que apresente riscos de *Reentrancy*, *Integer Overflow* ou falhas de controle de acesso (Access Control) detectados por ferramentas SAST \[[3](#ref-3)\]\[[13](#ref-13)\].
*   **Integridade da Cadeia de Suprimentos (SCA):** Garantir que a infraestrutura (imagens Docker) e bibliotecas de terceiros sejam verificadas contra vulnerabilidades conhecidas (CVEs) antes da compilação \[[5](#ref-5)\]\[[10](#ref-10)\].
*   **Auditoria de Processo Imutável:** Utilizar a própria tecnologia blockchain para registrar logs de auditoria e hashes dos relatórios de segurança, garantindo que o processo de conformidade não foi adulterado \[[7](#ref-7)\]\[[12](#ref-12)\].
*   **Proteção de Segredos:** Implementar uma gestão rigorosa de chaves privadas para o deploy, utilizando conceitos de **HSM (Hardware Security Module)** ou cofres de segredos para mitigar o risco de vazamento de credenciais em ambiente de CI \[[8](#ref-8)\]\[[W1](#ref-W1)\].
*   **Análise de Bytecode:** Complementar a análise do código-fonte com a inspeção do bytecode gerado, assegurando que o compilador não introduziu anomalias \[[9](#ref-9)\].

### 1.3. Papéis e Responsabilidades (Matriz RACI)
De acordo com a Matriz de Responsabilidade do projeto \[[W2](#ref-W2)\], a operação desta arquitetura é dividida em três frentes principais:

1.  **Especialista em Desenvolvimento (Dev):**
    *   **Responsabilidade:** Implementação da lógica de negócio e correção de vulnerabilidades apontadas pelo pipeline.
    *   **Foco Técnico:** Escrita de testes unitários robustos e aderência aos padrões de codificação (Linting) \[[11](#ref-11)\]\[[13](#ref-13)\].

2.  **Especialista em Segurança (Sec):**
    *   **Responsabilidade:** Configuração e manutenção das ferramentas de segurança (SAST/DAST/SCA) e definição das políticas de "Build Fail".
    *   **Foco Técnico:** Hardening dos runners de CI/CD e análise de falsos positivos nos relatórios de ferramentas como Slither e Snyk \[[3](#ref-3)\]\[[6](#ref-6)\]\[[W3](#ref-W3)\].

3.  **Especialista em Blockchain:**
    *   **Responsabilidade:** Governança on-chain, otimização de Gas para deploy e gestão de ambientes de Testnet e Mainnet.
    *   **Foco Técnico:** Validação da integridade dos logs de auditoria na blockchain e monitoramento pós-deploy \[[7](#ref-7)\]\[[12](#ref-12)\].

---

## 2. Topologia do Pipeline

A arquitetura do pipeline foi desenhada para maximizar a detecção precoce de falhas (fase de pré-commit e CI inicial), minimizando o custo computacional e de Gas em estágios avançados \[[12](#ref-12)\].

### 2.1. Fluxo "Shift-Left": Do Commit ao Deploy
O fluxo segue uma progressão rigorosa onde cada estágio atua como um filtro. Se um componente falha em um "Security Gate", o fluxo é interrompido imediatamente, notificando os responsáveis via Jenkins \[[6](#ref-6)\]\[[13](#ref-13)\].

## 2.2. Comparativo de Estratégias de Validação
Abaixo, detalhamos as duas abordagens consideradas para este projeto: a **Versão A (Linear Clássica)**, utilizada para validações rápidas de integração, e a **Versão B (Otimizada DevSecOps)**, utilizada para garantir a integridade total do contrato antes do deploy em redes externas.

### 2.2.1. Versão A: Fluxo Linear Clássico (Staging Púbico)
Nesta versão, os testes dinâmicos (DAST) ocorrem após o contrato já ter sido enviado para a rede de teste (Sepolia).

*   **Uso:** Recomendado apenas para estágios iniciais de desenvolvimento ou testes de conectividade com serviços externos reais (oráculos, bridges).
*   **Risco:** Se o Fuzzing encontrar uma falha, o código vulnerável já estará público e registrado permanentemente na Testnet \[[11](#ref-11)\].

```mermaid
graph TD
    %% Estágio Local
    subgraph Local_Dev [Desenvolvimento Local]
        A[Escrita de Código .sol] --> B[Linting: Solhint]
        B --> C[Testes Unitários: Foundry]
    end

    %% Estágio CI
    subgraph CI_Pipeline [Jenkins CI]
        D{Push / PR} --> E[SCA: Trivy]
        E --> F[SAST: Slither]
        F --> G[Análise de Bytecode: IA/DNN]
        G --> H{Security Gate: NIST 800-204D}
    end

    %% Estágio Teste Dinâmico
    subgraph DAST_Stage [Homologação & DAST]
        H -- Pass --> I[Deploy: Sepolia]
        I --> J[Fuzzing: Foundry/Echidna]
        J --> K[Verificação: Etherscan/Sourcify]
    end

    %% Estágio Auditoria e Produção
    subgraph Delivery [Deploy & Auditoria]
        K --> L[Assinatura Segura: HSM/Vault]
        L --> M[Deploy: Mainnet]
        M --> N[(Audit Log: Blockchain)]
    end

    %% Fluxo de Falha
    H -- Fail --> O[Notificar Equipe Sec/Dev]
    O --> A
```

### 2.2.2. Versão B: Fluxo Otimizado DevSecOps (Pre-deploy Forking)
Esta versão introduz o conceito de **"Simulação de Fidelidade Ambiental"**. O pipeline cria um fork local da rede de destino (via **Foundry/Anvil**) e executa o deploy e o DAST em um ambiente isolado na memória do runner de CI \[[3](#ref-3)\]\[[12](#ref-12)\].

*   **Uso:** Padrão obrigatório para Auditoria e Produção (Referência NIST SP 800-204D).
*   **Vantagem:** Permite detectar falhas dinâmicas complexas sem expor o contrato ao público e sem custo de Gas real \[[5](#ref-5)\]\[[13](#ref-13)\].

```mermaid
graph TD

    %% Estágio Local

    subgraph Local_Dev [1. Desenvolvimento Local]

        A[Código Solidity] --> B[Linting & Unit Tests]

    end



    %% Estágio CI - Análise Estática

    subgraph CI_Static [2. CI: Análise Estática]

        C{Push / PR} --> D[SCA: Trivy]

        D --> E[SAST: Slither]

        E --> F[Bytecode Analysis: IA]

    end



    %% Estágio CI - Análise Dinâmica (Privada)

    subgraph CI_Dynamic [3. CI: Fuzzing & Forking]

        F --> G[Criar Fork Local: Foundry/Anvil]

        G --> H[Deploy no Fork Privado]

        H --> I[DAST: Foundry/Echidna]

    end



    %% Decisão Técnica

    I --> J{Security Gate: NIST 800-204D}



    %% Estágio Redes Públicas

    subgraph Public_Networks [4. Homologação & Produção]

        J -- Pass --> K[Deploy Real: Sepolia]

        K --> L[Verificação de Contrato: Etherscan]

        L --> M[Assinatura HSM: Deploy Mainnet]

    end



    %% Fluxo de Falha

    J -- Fail --> N[Abortar & Notificar]

    N --> A
```

**Descrição das Etapas:**
1.  **Pré-Commit:** O desenvolvedor executa linters e testes locais para garantir que erros básicos de sintaxe e lógica não subam para o repositório \[[11](#ref-11)\].
2.  **SCA & SAST:** No momento do Pull Request, o pipeline valida a infraestrutura e dependências de build (SCA) e a lógica estática (SAST). Aqui, o **Slither** atua como gate obrigatório, enquanto o **Mythril** deixa de ser gate padrão e passa a ser acionado sob demanda para bytecode, caminhos simbólicos e PRs de alto risco \[[3](#ref-3)\]\[[13](#ref-13)\].
3.  **Bytecode Analysis:** O pipeline inspeciona o bytecode compilado para garantir que o compilador Solidity não introduziu bugs de otimização ou vulnerabilidades de baixo nível \[[9](#ref-9)\].
4.  **Security Gate:** Baseado nas normas do **NIST SP 800-204D**, o build é abortado se houver vulnerabilidades de severidade 'High' ou 'Critical' \[[5](#ref-5)\].
5.  **Audit Trail:** Uma vez aprovado, o hash do relatório de sucesso é enviado para um contrato inteligente de auditoria, garantindo a integridade do processo de conformidade \[[7](#ref-7)\]\[[12](#ref-12)\].

### 2.2. Ambientes de Execução
A segregação de ambientes garante que ativos reais nunca sejam expostos a códigos em fase de teste \[[8](#ref-8)\]\[[11](#ref-11)\].

| Ambiente | Tecnologia Base | Objetivo Principal | Gestão de Chaves |
| :--- | :--- | :--- | :--- |
| **Desenvolvimento** | Foundry (Anvil) | Testes rápidos, debug de logs e traces de chamadas. | Chaves efêmeras (Locais). |
| **Teste (CI)** | Docker Runners | Execução isolada de scanners e Fuzzing de estado. | Jenkins Credentials (Protegidos). |
| **Homologação** | Testnets (Sepolia) | Simulação real de latência, Gas e integração com Oráculos. | Chaves de Testnet (Baixo valor). |
| **Produção** | Ethereum | Deploy final da aplicação imutável. | **HSM / Cold Storage** \[[8](#ref-8)\]. |

*   **Nota sobre Testnets:** Em conformidade com as tendências de 2025, utilizamos a **Sepolia** (Ethereum) devido à estabilidade e paridade com as redes principais \[[12](#ref-12)\].

# 3. Stack de Ferramentas de Segurança

A eficácia desta arquitetura reside na "Defesa em Profundidade", onde cada ferramenta é configurada para capturar vulnerabilidades que as anteriores podem ignorar \[[3](#ref-3)\]\[[11](#ref-11)\].

## 3.1. Análise Estática (SAST): Slither, Mythril sob demanda e ferramentas em avaliação

A análise estática é realizada em duas camadas complementares para maximizar a cobertura de detecção sem sacrificar a velocidade do pipeline \[[13](#ref-13)\].

- **Slither (Heurística e Detectores):** Utilizado como o primeiro scanner devido à sua alta velocidade. Ele mapeia o código Solidity em uma representação intermediária (SlithIR) para detectar padrões de erro comuns, como reentrância básica, variáveis não inicializadas e sombras de estado \[[12](#ref-12)\]\[[13](#ref-13)\].

    - **Papel no RACI:** O Especialista em Segurança define os detectores ativos; o Desenvolvedor corrige os apontamentos antes do merge.

- **Mythril (Execução Simbólica sob demanda):** O Mythril continua disponível para análise profunda, mas não será etapa obrigatória de todo Pull Request. Ele deve ser usado em execuções manuais, noturnas ou em PRs de alto risco, especialmente quando for necessário investigar bytecode final, contratos já implantados ou caminhos simbólicos complexos \[[3](#ref-3)\]\[[11](#ref-11)\].

    - **Motivo da decisão:** A execução simbólica é computacionalmente cara, sofre com explosão de caminhos e tende a exigir calibração de timeout/profundidade. Em uma pipeline diária, isso aumenta latência e risco de falsos positivos; por isso, o Mythril passa a complementar o Slither em vez de bloquear o fluxo padrão \[[8](#ref-8)\].

- **Ferramentas em avaliação:** Aderyn, Medusa e Halmos são possibilidades futuras, mas ainda não entram na arquitetura oficial. Elas devem ser analisadas separadamente quanto a cobertura, falsos positivos, tempo de execução, integração com CI e maturidade antes de qualquer decisão de adoção.


## 3.2. Análise de Dependências (SCA) e SBOM: Trivy

Dada a importância de um ambiente de execução íntegro, a segurança da infraestrutura do pipeline e da cadeia de suprimentos é uma prioridade \[[5](#ref-5)\]\[[10](#ref-10)\].

- **Trivy (SCA de Infraestrutura):** O pipeline utiliza o Trivy para escanear as imagens Docker utilizadas nos runners e os arquivos de manifesto de sistema, detectando vulnerabilidades conhecidas (CVEs) em pacotes de SO e bibliotecas de suporte.

- **Geração de SBOM:** Em conformidade com o **NIST SP 800-204D**, o pipeline gera automaticamente um documento **SBOM (Software Bill of Materials)** em formato CycloneDX ou SPDX para os artefatos de infraestrutura. Este documento serve como um inventário imutável das versões de software utilizadas no processo de build \[[5](#ref-5)\]\[[10](#ref-10)\].

    - **Security Gate:** O build é interrompido se uma dependência de infraestrutura com vulnerabilidade de severidade "High" for detectada e não houver um patch disponível \[[5](#ref-5)\].


## 3.3. Análise Dinâmica (DAST) e Fuzzing: Foundry & Echidna

Para a **Versão B (Otimizada)** do pipeline, o teste dinâmico é executado em um ambiente de **Forking Privado** \[[11](#ref-11)\].

- **Foundry (Forge/Anvil):** Atua como o motor de orquestração do fork da rede de destino (Sepolia). Ele permite que o DAST seja executado com dados reais da rede, mas sem custos de Gas \[[12](#ref-12)\].

- **Echidna (Fuzzing de Invariantes):** Diferente de testes unitários que testam entradas fixas, o Echidna bombardeia o contrato com milhares de transações aleatórias para tentar quebrar "invariantes" (ex: "o saldo total do contrato nunca deve ser menor que a soma dos depósitos dos usuários") \[[3](#ref-3)\]\[[12](#ref-12)\].

    - **Diferencial:** Esta etapa é a última barreira antes do deploy em rede pública, garantindo que o contrato é resiliente a ataques de manipulação de estado \[[3](#ref-3)\].


## 3.4. Análise de Bytecode via Deep Learning

Como camada adicional de inovação e segurança, o pipeline integra uma análise de bytecode baseada em **Redes Neurais Profundas (DNN)** \[[9](#ref-9)\].

- **Objetivo:** Capturar anomalias introduzidas durante a compilação ou vulnerabilidades "Zero-Day" que ainda não possuem detectores criados para Slither ou Mythril. A análise foca nos **Opcodes** gerados, garantindo que a semântica do código executável na EVM seja condizente com o código-fonte original \[[9](#ref-9)\].
### Tabela Resumo da Stack Técnica

| Categoria  | Ferramenta        | Método                 | Alvo                       |
| ---------- | ----------------- | ---------------------- | -------------------------- |
| **SAST**   | Slither           | Heurística / Padrões   | Código-fonte (.sol)        |
| **SAST**   | Mythril           | Execução Simbólica     | Bytecode / EVM State (sob demanda) |
| **SCA**    | Trivy             | Análise de CVEs        | Dependências / Imagens Docker / Infra |
| **SBOM**   | CycloneDX         | Documentação Normativa | Inventário de Infra \[[5](#ref-5)\] |
| **DAST**   | Foundry / Echidna | Fuzzing de Invariantes | Fork de Rede (Privado)     |
| **IA/DNN** | Custom Model      | Deep Learning          | Bytecode Opcodes \[[9](#ref-9)\]       |

---
# 4. Governança e Compliance

A governança do pipeline DevSecOps é baseada na tríade: **Políticas de Bloqueio (Security Gates)**, **Gestão de Identidade (RBAC)** e **Integridade de Chaves (HSM)** \[[5](#ref-5)\]\[[8](#ref-8)\]\[[12](#ref-12)\].

## 4.1. Definição de Security Gates (Critérios de Falha)
Em conformidade com o **NIST SP 800-204D**, estabelecemos critérios técnicos objetivos para interromper o fluxo de deploy (*Hard Gates*). O build será abortado automaticamente caso as ferramentas atinjam os seguintes limiares de risco \[[5](#ref-5)\] \[[6](#ref-6)\]:

| Ferramenta         | Critério de Falha (Build Fail)          | Justificativa Técnica                                                    |
| :----------------- | :-------------------------------------- | :----------------------------------------------------------------------- |
| **Slither**        | 1+ vulnerabilidade de severidade `High` | Proteção contra falhas lógicas críticas (ex: Reentrancy) \[[13](#ref-13)\].           |
| **Trivy (SCA)**    | 1+ CVE de nível `Critical` sem patch    | Evita ataques de Supply Chain em imagens Docker \[[10](#ref-10)\].                   |
| **Foundry (Fuzz)** | Qualquer quebra de Invariante detectada | Garante que as propriedades matemáticas do contrato são respeitadas \[[3](#ref-3)\]. |
| **IA (Bytecode)**  | Score de similaridade maliciosa > 80%   | Alerta para anomalias de baixo nível não detectadas por regras \[[9](#ref-9)\].      |

## 4.2. Gestão de Segredos e Chaves (HSM e PKCS#11)
A segurança do deploy final depende da proteção da chave privada da carteira de "Deployer". Seguindo a arquitetura proposta na **Tese do Politecnico di Torino**, não armazenamos chaves privadas em variáveis de ambiente simples \[[8](#ref-8)\].

*   **Ambiente de Produção:** O deploy é assinado através de um **HSM (Hardware Security Module)** compatível com o padrão **PKCS#11**. O pipeline solicita a assinatura ao módulo, garantindo que a chave nunca deixe o hardware seguro \[[8](#ref-8)\].
*   **Ambiente de Staging/CI:** Utilizamos o **Jenkins Credentials** com criptografia em repouso e rotação periódica de chaves para a rede de teste (Sepolia) \[[13](#ref-13)\].

## 4.3. Auditoria Imutável On-Chain
Para garantir o "não-repúdio" (garantia de que um teste foi realizado e não alterado), os metadados do pipeline são registrados em uma blockchain de auditoria \[[7](#ref-7)\]\[[12](#ref-12)\].

*   **Fluxo de Registro:** Ao final de cada execução bem-sucedida, o hash (SHA-256) do relatório de segurança é enviado para um Smart Contract de Auditoria via **Webhooks** \[[8](#ref-8)\]\[[12](#ref-12)\].
*   **Controle de Acesso (RBAC):** O contrato de auditoria utiliza controle de acesso baseado em papéis (RACI). Apenas o endereço do **Especialista em Segurança** ou o **Runner de CI** autorizado pode registrar novos logs de conformidade \[[12](#ref-12)\].

```mermaid
sequenceDiagram
    participant CI as Pipeline (Jenkins)
    participant SEC as Security Specialist (Sec)
    participant BC as Audit Contract (Blockchain)
    participant HSM as HSM (Signer)

    CI->>CI: Executa SAST/DAST
    CI->>SEC: Solicita Revisão (Se necessário)
    SEC->>CI: Aprovação Manual
    CI->>HSM: Solicita Assinatura de Deploy
    HSM-->>CI: Payload Assinado
    CI->>BC: Registra Hash do Relatório (Log Imutável)
    CI->>Mainnet: Deploy do Smart Contract
```

## 4.4. Conformidade com Normas Internacionais
Esta arquitetura atende aos requisitos de transparência e rastreabilidade exigidos pela **Executive Order 14028** (EUA) e as diretrizes do **SSDF (Secure Software Development Framework)** \[[5](#ref-5)\]\[[10](#ref-10)\].

---

# 5. Auditoria e Imutabilidade

A auditoria on-chain resolve o problema da "confiança centralizada" em servidores de log tradicionais. Ao registrar os hashes dos relatórios de segurança na blockchain, garantimos que os registros de conformidade são à prova de adulteração (tamper-proof) e auditáveis por terceiros \[[7](#ref-7)\] \[[12](#ref-12)\].

## 5.1. Registro de Evidências On-Chain
Seguindo as recomendações do **NIST SP 800-204D** sobre rastreabilidade, cada estágio crítico do pipeline gera uma "atestação" \[[5](#ref-5)\]. Esta atestação consiste em um hash SHA-256 do relatório técnico (JSON/PDF) gerado pelas ferramentas (Slither, Foundry, Trivy etc.) \[[8](#ref-8)\].

*   **Integridade dos Dados:** O pipeline não armazena o relatório completo on-chain (devido ao custo de Gas), mas sim o seu hash representativo. Isso permite que um auditor verifique se o relatório offline coincide exatamente com a versão aprovada no momento do deploy \[[7](#ref-7)\] \[[11](#ref-11)\].
*   **Não-Repúdio:** Como o registro é assinado digitalmente pelo runner do pipeline (identidade verificada via RBAC), não há como negar que um determinado teste foi executado com sucesso \[[12](#ref-12)\].

## 5.2. Estrutura do Smart Contract de Auditoria (`DevSecOpsLogger.sol`)
Baseado no modelo proposto por **Kalyan (2025)** e **Jaikrishnan (2025)**, o contrato de auditoria é implementado em Solidity e reside em uma rede de baixo custo (Sidechain ou Subnet privada) \[[7](#ref-7)\]\[[12](#ref-12)\].

### Estrutura de Dados (Solidity)
```solidity
struct AuditEntry {
    string commitID;       // ID do commit no GitHub/outro
    bytes32 reportHash;    // Hash SHA-256 do relatório de segurança
    uint256 timestamp;     // Data/Hora do registro
    string toolName;       // Nome da ferramenta (ex: Slither)
    bool status;           // Pass/Fail
    address triggerer;     // Endereço do Runner que enviou o log
}

mapping(string => AuditEntry[]) public projectAuditTrail;
```

## 5.3. Integração via Webhooks e Daemon Services
A comunicação entre o **Jenkins** e a blockchain ocorre através de um serviço intermediário (*Oracle/Daemon*) que escuta os eventos do pipeline via **Webhooks** \[[8](#ref-8)\].

1.  **Gatilho:** O pipeline conclui o Job de SAST/DAST.
2.  **Webhooks:** O Jenkins envia o JSON de resultados para o serviço *Daemon* \[[8](#ref-8)\].
3.  **Assinatura:** O *Daemon* solicita ao **HSM** a assinatura da transação \[[8](#ref-8)\].
4.  **On-Chain:** A transação é enviada para a rede de auditoria, registrando a entrada de auditoria \[[12](#ref-12)\].

## 5.4. Consulta e Verificabilidade por Stakeholders
Stakeholders (Gerentes de Projeto, Auditores Externos) podem verificar a conformidade sem acessar o código-fonte ou o GitHub \[[12](#ref-12)\].

*   **DApp de Auditoria:** Uma interface simples (HTML5 + Web3.js) permite que o auditor conecte sua carteira via **MetaMask** e consulte o histórico de auditoria por `ProjectID` ou `CommitID` \[[7](#ref-7)\].
*   **Transparência Real-Time:** O Especialista em Blockchain monitora as transações de auditoria em tempo real, garantindo que o throughput do pipeline não seja afetado (impacto de latência detectado em testes é inferior a 2%) \[[12](#ref-12)\].

---

### Fluxo Lógico de Auditoria

| Passo | Ação | Local | Referência |
| :--- | :--- | :--- | :--- |
| **1** | Geração do Relatório (JSON) | CI Runner | \[[13](#ref-13)\] |
| **2** | Cálculo do Hash SHA-256 | CI Runner | \[[5](#ref-5)\] |
| **3** | Disparo de Webhook de Sucesso | GitHub -> Oracle | \[[8](#ref-8)\] |
| **4** | Registro do Hash via Smart Contract | Blockchain | \[[7](#ref-7)\]\[[12](#ref-12)\] |
| **5** | Consulta Pública de Verificação | Frontend DApp | \[[7](#ref-7)\] |

---

# 6. Plano de Resposta a Incidentes (Pós-Deploy)

A segurança em DevSecOps não termina com o deploy. Dada a natureza hostil do ambiente de rede principal (Mainnet), a arquitetura prevê uma camada de **Monitoramento Ativo** e **Mecanismos de Pausa Emergencial** para conter danos em caso de exploits detectados \[[3](#ref-3)\] \[[12](#ref-12)\].

## 6.1. Monitoramento On-Chain em Tempo Real
Utilizamos uma abordagem adaptativa para detectar anomalias comportamentais que os testes estáticos não poderiam prever \[[3](#ref-3)\].

*   **Observabilidade de Infraestrutura:** Implementação de dashboards no **Grafana** utilizando **Prometheus** para coletar métricas de transações, picos de consumo de Gas e frequência de chamadas a funções críticas \[[12](#ref-12)\].
*   **Agentes de IA Monitoradores:** Em conformidade com a referência **ID 3 (IEEE 2025)**, o pipeline integra agentes autônomos que analisam o comportamento do contrato na rede. Estes agentes aprendem com incidentes passados para identificar padrões de ataques de *flash loans* ou tentativas de exaustão de reentrância em tempo real \[[3](#ref-3)\].
*   **Alertas Automatizados:** O Especialista em Segurança e o Especialista em Blockchain são notificados via canais críticos (ex: PagerDuty ou Webhooks) sempre que uma transação violar uma política de segurança pré-definida (ex: tentativa de acesso à função `selfdestruct`) \[[12](#ref-12)\].

## 6.2. Estratégias de Emergência e Resiliência
Para mitigar perdas financeiras durante um ataque, a arquitetura exige a implementação de padrões de design de segurança no desenvolvimento Solidity \[[11](#ref-11)\].

### 6.1.1. Circuit Breakers (Padrão Pausable)
Todos os contratos de movimentação de ativos devem implementar o padrão **Pausable** da OpenZeppelin.
*   **Gatilho de Emergência:** No caso de detecção de uma vulnerabilidade crítica on-chain, o Especialista em Segurança ou o Especialista em Blockchain (conforme definido no RACI) pode acionar o "Circuit Breaker", interrompendo temporariamente todas as transferências até que o patch seja validado \[[11](#ref-11)\].

### 6.1.2. Secure Rollback e Patching (Proxy Patterns)
Seguindo a lógica de **ID 7 (Kalyan 2025)** e **ID 11 (Vienna 2021)**, adotamos uma estratégia de atualização segura:
*   **Rollback Seguro:** Se um novo deploy apresentar anomalias, o pipeline utiliza um script de "Secure Rollback Trigger" para apontar o contrato Proxy de volta para a última versão estável registrada na blockchain de auditoria \[[7](#ref-7)\].
*   **Patching via Upgrade:** Vulnerabilidades descobertas em produção são corrigidas via pipeline DevSecOps (Versão B), passando por todos os Security Gates antes de serem aplicadas ao contrato original através do padrão **Transparent Proxy** ou **UUPS** \[[11](#ref-11)\].

## 6.3. Governança de Chaves no Incidente
Em situações de crise, a agilidade na resposta é equilibrada pela segurança do **HSM** \[[8](#ref-8)\].
*   As chaves de administração (*Admin Keys*) com poder de pausa são armazenadas em hardware seguro, exigindo autenticação multifatorial (MFA) para evitar que um único ponto de falha comprometa o controle do contrato \[[8](#ref-8)\].

---
###  Matriz de Resposta Rápida

| Evento Detectado        | Ferramenta de Detecção   | Ação Imediata               | Responsável (RACI) |
| :---------------------- | :----------------------- | :-------------------------- | :----------------- |
| **Pico de Reentrância** | Agente IA / Prometheus   | Ativar `Pause()` via HSM    | Sec / Blockchain   |
| **Injeção de Código**   | Bytecode Scanner (IA)    | Bloquear Deploy/Atualização | Sec                |
| **Exploit de Oráculo**  | Monitoramento de Eventos | Interromper Feed de Preços  | Blockchain         |

---

## Bibliografia de Referência

* <a id="ref-3"></a> **\[3\] DINH, N. et al. (2025).** *Enhancing Smart Contract Security Through DevSecOps: An Adaptive Approach for Vulnerability Detection*. IEEE Access.
* <a id="ref-5"></a> **\[5\] NIST (2024).** *NIST SP 800-204D: Strategies for the Integration of Software Supply Chain Security in DevSecOps CI/CD Pipelines*.
* <a id="ref-6"></a> **\[6\] FRANÇA, R. P. & SILVA, V. B. (2022).** *DevSecOps - integração da segurança contínua em pipelines*. SBC / IFF.
* <a id="ref-7"></a> **\[7\] KALYAN, N. S. V. (2025).** *Blockchain-Enabled DevSecOps Pipeline for Automated Compliance and Security Audits*. IJRASET.
* <a id="ref-8"></a> **\[8\] ZANFARDINO, D. (2023).** *Smart Contract and DevSecOps*. Master Thesis, Politecnico di Torino.
* <a id="ref-9"></a> **\[9\] MI, F. et al. (2023).** *An Automated Vulnerability Detection Framework for Smart Contracts (Bytecode analysis)*. arXiv / Univ. Texas.
* <a id="ref-19"></a> **\[10\] ADELUSI, B. S. et al. (2023).** *Blockchain-Integrated SBOM for Real-Time Vulnerability Detection*. IJSRCE.
* <a id="ref-11"></a> **\[11\] WOHRER, M. & ZDUN, U. (2021).** *DevOps for Ethereum Blockchain Smart Contracts*. University of Vienna.
* <a id="ref-12"></a> **\[12\] JAIKRISHNAN, J. et al. (2025).** *A Blockchain Integrated DevSecOps Framework for Secure and Transparent Pipelines*. IEEE / ICICNIS.
* <a id="ref-13"></a> **\[13\] SOUTHWORKS (2021).** *Continuous Integration for Smart Contracts*. Medium Technical Report.
* <a id="ref-W1"></a> **\[W1\] Wiki do Projeto.** *Stack de Tecnologia do Projeto*.
* <a id="ref-W2"></a> **\[W2\] Wiki do Projeto.** *Matriz de Responsabilidade (RACI)*.
* <a id="ref-W3"></a> **\[W3\] Wiki do Projeto.** *Relatório de Qualificação de Ferramentas*.
