# Detalhamento Técnico: Ferramentas SCA

## 1. Trivy (Aqua Security) [[1]](#ref-1)[[2]](#ref-2)[[3]](#ref-3)[[4]](#ref-4)
O Trivy [[1]](#ref-1)[[2]](#ref-2)[[3]](#ref-3)[[4]](#ref-4) é uma ferramenta de segurança "all-in-one" que se tornou o padrão para **SCA (Software Composition Analysis)** e **IaC (Infrastructure as Code) scanning**. No contexto de Blockchain, ele protege o que está *ao redor* do contrato.

### 1.1. Fundamentação Técnica: Abrangência de Supply Chain
O Trivy não analisa a lógica do Solidity, mas sim as vulnerabilidades das bibliotecas e do ambiente:
- **SCA (Software Composition):** Ele escaneia os arquivos `package.json`, `package-lock.json` ou `yarn.lock` (comuns em projetos Hardhat) e os cruza com múltiplas bases de dados de vulnerabilidades (CVE, GitHub Advisory, etc.) [[1]](#ref-1).
- **Secret Scanning:** Detecta chaves privadas, mnemônicos ou APIs de provedores (como Infura/Alchemy) acidentalmente "hardcoded" no repositório [[2]](#ref-2).
- **Misconfigurations (IaC):** Se o seu projeto usa Docker para rodar nós ou GitHub Actions para a pipeline, o Trivy escaneia o `Dockerfile` e arquivos `.yaml` em busca de configurações inseguras (ex: rodar como root) [[3]](#ref-3).

### 1.2. Integração na Pipeline DevSecOps
- **Velocidade:** É extremamente rápido, podendo ser executado em cada commit.
- **Output:** Gera relatórios em formato JSON ou SARIF [[4]](#ref-4), integrando-se nativamente ao painel de segurança do GitHub.
- **Uso Recomendado:** Como um "gatekeeper" de dependências. Ele impede que o contrato seja compilado se uma biblioteca importada (ex: `@openzeppelin/contracts`) tiver uma vulnerabilidade crítica conhecida.

---

## 2. Solhint (Protofire) [[5]](#ref-5)[[6]](#ref-6)
O Solhint [[5]](#ref-5)[[6]](#ref-6) é o **Linter** de referência para a comunidade Solidity. Ele foca na conformidade do código com o guia de estilo oficial e em padrões básicos de segurança.

### 2.1. Fundamentação Técnica: Análise Baseada em Regras
Diferente do Slither (que usa uma representação intermediária complexa), o Solhint utiliza **análise baseada em regras (pattern matching)** sobre o AST (Abstract Syntax Tree) do Solidity [[5]](#ref-5)[[6]](#ref-6).
- **Segurança (Security Rules):** Possui um conjunto de regras específicas (`reentrancy`, `avoid-sha3`, `avoid-low-level-calls`, `check-send-result`) [[5]](#ref-5)[[6]](#ref-6). Embora mais simples que o Slither, ele captura erros comuns durante a escrita.
- **Melhores Práticas:** Garante que funções tenham visibilidade explícita, que variáveis de estado sejam nomeadas corretamente e que o código seja legível, o que indiretamente reduz a probabilidade de bugs lógicos.
- **Customização:** Permite que a equipe crie regras customizadas através de um arquivo `.solhint.json` [[5]](#ref-5), adaptando a ferramenta às necessidades específicas do projeto (ex: proibir o uso de certas funções internas).

### 2.2. Uso na Pipeline DevSecOps
- **Primeira Linha de Defesa:** Deve ser a primeira ferramenta a rodar. Se o código não segue o linter, ele nem deve ser submetido às ferramentas mais pesadas (como Mythril).
- **Feedback Loop:** Fornece feedback quase instantâneo para o desenvolvedor (especialmente via extensões no VS Code) [[6]](#ref-6).

---

# Comparativo Acadêmico: SCA vs. Linting

| Ferramenta | Categoria | Foco | Momento da Pipeline |
| :--- | :--- | :--- | :--- |
| **Trivy** [[1]](#ref-1)[[2]](#ref-2)[[3]](#ref-3)[[4]](#ref-4) | SCA / Infra | Bibliotecas (npm), Segredos e Docker. | Build / Pre-Deploy |
| **Solhint** [[5]](#ref-5)[[6]](#ref-6) | Linting | Estilo de código e regras de segurança simples. | Pre-Commit / Linting |

### Por que ambos são necessários?
Academicamente, o **Solhint** trata da **Qualidade Interna** (o código que você escreve), enquanto o **Trivy** trata da **Qualidade Externa** (as dependências que você herda). Em um ecossistema onde contratos dependem fortemente de bibliotecas de terceiros, negligenciar o SCA (Trivy) é tão perigoso quanto ter um bug no próprio código.

## Bibliografia de Referência

* <a id="ref-1"></a>**[1] Trivy Docs.** *Vulnerability Scanning*. Disponível em: <https://trivy.dev/v0.45/docs/scanner/vulnerability/>
* <a id="ref-2"></a>**[2] Trivy Docs.** *Secret Scanning*. Disponível em: <https://trivy.dev/docs/v0.52/scanner/secret/>
* <a id="ref-3"></a>**[3] Trivy Docs.** *Misconfiguration Scanning*. Disponível em: <https://trivy.dev/docs/v0.50/scanner/misconfiguration/>
* <a id="ref-4"></a>**[4] Trivy Docs.** *Reporting*. Disponível em: <https://trivy.dev/docs/dev/docs/configuration/reporting/>
* <a id="ref-5"></a>**[5] Solhint.** *Official Documentation*. Disponível em: <https://protofire.github.io/solhint/>
* <a id="ref-6"></a>**[6] protofire/solhint.** *GitHub Repository*. Disponível em: <https://github.com/protofire/solhint>
