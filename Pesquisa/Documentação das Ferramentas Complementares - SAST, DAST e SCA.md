# Documentação das Ferramentas Complementares - SAST, DAST e SCA

## 1. Objetivo

Esta documentação consolida as ferramentas que permanecem no radar técnico do projeto como **complementares**, **sob demanda** ou **em avaliação**, separadas por SAST, DAST e SCA. A lista não altera a toolchain principal obrigatória definida para a pipeline DevSecOps de smart contracts.

O objetivo é deixar claro:

1. Qual papel cada ferramenta pode cumprir.
2. Por que ela não entra automaticamente como gate obrigatório.
3. Qual ação é recomendada antes de qualquer adoção formal.

## 2. Critério de Classificação

| Status | Significado | Implicação na Pipeline |
| :--- | :--- | :--- |
| **Complementar** | Ferramenta útil para reforçar uma camada já coberta pela toolchain principal. | Pode ser usada em tarefas específicas, mas não bloqueia todos os PRs. |
| **Sob demanda** | Ferramenta acionada manualmente, em PRs críticos ou execuções agendadas. | Não roda em todo commit para evitar custo operacional. |
| **Em avaliação** | Ferramenta promissora, mas ainda sem PoC suficiente no projeto. | Deve ser testada antes de qualquer decisão de adoção. |
| **Não priorizada** | Ferramenta com valor histórico ou uso possível, mas desalinhada com a fase atual. | Não deve ser integrada no momento. |

## 3. Ferramentas Complementares SAST

| Ferramenta | Papel Complementar | Motivo para Não Ser Gate Principal | Ação Recomendada |
| :--- | :--- | :--- | :--- |
| **Mythril** [[1]](#ref-1) | Análise simbólica e inspeção de bytecode em contratos críticos. | Execução pesada, risco de explosão de caminhos, maior latência e necessidade de triagem manual. | Usar sob demanda, em PRs de alto risco, execuções noturnas ou investigação de bytecode final. |
| **Aderyn** [[2]](#ref-2) | Complemento SAST moderno para Solidity, com relatórios Markdown, JSON e SARIF. | Ainda precisa ser comparado com Slither em cobertura, falsos positivos e maturidade dos detectores. | Executar PoC contra Slither antes de qualquer adoção como etapa oficial. |
| **Solhint** [[3]](#ref-3) | Linter Solidity para estilo, boas práticas e regras simples de segurança. | Não substitui SAST profundo; atua mais em qualidade e higiene de código do que em análise semântica avançada. | Usar como lint/pre-commit ou etapa rápida antes de Slither. |
| **Semgrep** [[4]](#ref-4) | Motor de regras customizadas para padrões internos e code smells. | Não possui a mesma profundidade de análise Solidity/EVM que Slither. | Avaliar para regras específicas do projeto, principalmente padrões de código proibidos. |
| **Securify v2.0** [[5]](#ref-5) | Análise formal/estática de contratos, útil como referência acadêmica e auditoria pontual. | Menor atividade e maior risco de incompatibilidade com versões modernas de Solidity. | Não integrar no CI principal; manter apenas como referência ou auditoria experimental. |
| **SonarQube** [[6]](#ref-6) | Plataforma geral de qualidade de código e governança técnica. | Não possui suporte nativo forte para Solidity; depende de plugins ou cobertura indireta. | Usar apenas se o projeto já tiver SonarQube corporativo para outras linguagens. |
| **Horusec** [[7]](#ref-7) | Orquestrador de scanners SAST e secret scanning para projetos poliglotas. | Adiciona camada de abstração sobre ferramentas que podem ser integradas diretamente. | Não priorizar; considerar apenas se houver necessidade de dashboard centralizado. |
| **Betterscan CE** [[8]](#ref-8) | Wrapper/orquestrador para múltiplos scanners e relatórios consolidados. | Reduz controle fino de versões e configurações das ferramentas-base. | Não integrar agora; reavaliar somente em cenário multi-repositório/multi-linguagem. |
| **HuskyCI** [[9]](#ref-9) | Plataforma de orquestração de análise em CI. | Similar a Horusec/Betterscan; cria dependência operacional adicional. | Não priorizar enquanto a estratégia for integrar ferramentas-fonte diretamente. |
| **Framework baseado em GPT/LLM** | Revisão assistida por IA para hipóteses, explicações e triagem. | Não determinístico, sujeito a alucinações, falsos positivos e falsos negativos. | Usar apenas como apoio à revisão humana, nunca como gate automático. |

### Decisão SAST

A ferramenta principal continua sendo **Slither**. As complementares entram em três grupos:

- **Uso prático imediato:** Solhint e Mythril sob demanda.
- **PoC recomendada:** Aderyn e Semgrep.
- **Baixa prioridade operacional:** Securify, SonarQube, Horusec, Betterscan CE, HuskyCI e LLMs como gate.

## 4. Ferramentas Complementares DAST

| Ferramenta | Papel Complementar | Motivo para Não Ser Gate Principal | Ação Recomendada |
| :--- | :--- | :--- | :--- |
| **Medusa** [[10]](#ref-10) | Fuzzing EVM paralelo e guiado por cobertura, com potencial para campanhas longas. | Ainda precisa ser validado contra Foundry/Echidna no contexto do projeto. | Executar PoC comparando cobertura, tempo, achados e facilidade de integração. |
| **Halmos** [[11]](#ref-11) | Symbolic testing usando testes Foundry/Solidity como especificações. | Não é DAST clássico; execução simbólica pode ser cara e limitada por bounds. | Avaliar em invariantes críticos e funções sensíveis, sem gate diário. |
| **Mythril** [[1]](#ref-1) | Execução simbólica sobre bytecode e contratos já implantados. | Pode ser lento, gerar ruído e exigir calibração de timeout/profundidade. | Usar em PRs críticos, auditoria de bytecode ou investigação manual. |
| **Manticore** [[12]](#ref-12) | Framework programável para execução simbólica/concólica. | Maior complexidade técnica; exige scripts Python e conhecimento especializado. | Não priorizar; manter como possibilidade futura para auditorias avançadas. |
| **SmartBugs** [[13]](#ref-13) | Orquestração e comparação de múltiplas ferramentas de análise. | Não é scanner único; pode duplicar ferramentas e aumentar tempo de pipeline. | Usar em auditorias comparativas, benchmark e pré-release, não em todo PR. |

### Decisão DAST

A camada DAST principal continua baseada em **Foundry Fuzzing** e **Echidna**. As complementares devem ser usadas com cuidado:

- **PoC recomendada:** Medusa e Halmos.
- **Sob demanda:** Mythril.
- **Auditoria avançada ou benchmark:** Manticore e SmartBugs.

## 5. Ferramentas Complementares SCA

| Ferramenta | Papel Complementar | Motivo para Não Ser Gate Principal Único | Ação Recomendada |
| :--- | :--- | :--- | :--- |
| **Trivy** [[14]](#ref-14) | Scanner de vulnerabilidades, containers, IaC, segredos e SBOM. | Protege dependências e infraestrutura, mas não entende a lógica interna de contratos Solidity. | Usar como componente de SCA/infra, com políticas de severidade e relatórios SARIF/JSON. |
| **npm audit** [[15]](#ref-15) | Auditoria nativa de dependências JavaScript/Node usadas por Hardhat, scripts e tooling. | Cobre pacotes npm, mas não vulnerabilidades semânticas de contratos Solidity importados. | Usar como checagem rápida complementar ao Trivy em projetos Node/Hardhat. |
| **Solução SCA customizada** | Mapeamento de imports Solidity, bibliotecas, versões, advisorys e riscos de upgradeability. | Ainda precisa ser desenvolvida e validada; não é ferramenta pronta. | Manter como necessidade estratégica para cobrir lacunas específicas de smart contracts. |

### Decisão SCA

No contexto de blockchain, SCA deve proteger duas superfícies:

1. **Ambiente de desenvolvimento e execução:** containers, imagens, pacotes npm, scripts e CI.
2. **Dependências Solidity:** bibliotecas importadas, contratos herdados, padrões proxy e versões de pacotes como OpenZeppelin.

Por isso, **Trivy** e **npm audit** ajudam na primeira camada, mas não resolvem totalmente a segunda. A recomendação é manter uma estratégia SCA/SBOM combinando ferramentas genéricas com análise específica de dependências Solidity.

## 6. Ordem Recomendada de Adoção

| Prioridade | Ferramenta | Motivo |
| :--- | :--- | :--- |
| **Alta** | Solhint | Baixo custo, feedback rápido e melhora higiene de código. |
| **Alta** | Trivy | Relevante para containers, IaC, SBOM, segredos e dependências de tooling. |
| **Média** | Mythril | Útil sob demanda para bytecode e caminhos simbólicos. |
| **Média** | Aderyn | Promissor como complemento SAST, mas precisa de comparação com Slither. |
| **Média** | Medusa | Promissor como complemento DAST, mas precisa de comparação com Foundry/Echidna. |
| **Média** | Halmos | Útil para propriedades críticas, mas exige validação operacional. |
| **Baixa** | SmartBugs | Melhor para benchmark/auditoria comparativa do que para CI diário. |
| **Baixa** | Semgrep | Útil para regras internas, mas não substitui analisadores Solidity especializados. |
| **Baixa** | Manticore | Poderoso, porém especializado e custoso para a fase atual. |

## 7. Recomendações de Uso na Pipeline

| Momento | Ferramentas Complementares Possíveis | Observação |
| :--- | :--- | :--- |
| **Pré-commit/local** | Solhint, npm audit | Feedback rápido e baixo custo. |
| **Pull Request padrão** | Trivy, Solhint, regras Semgrep pontuais | Não substituir Slither/Foundry; apenas reduzir ruído cedo. |
| **Pull Request crítico** | Mythril, Aderyn em modo experimental, Halmos em propriedades específicas | Requer triagem manual. |
| **Nightly/agendado** | Mythril, Medusa, SmartBugs | Bom para análises mais demoradas sem travar o feedback diário. |
| **Pré-release/auditoria** | SmartBugs, Medusa, Halmos, Manticore | Uso pontual para aumentar confiança antes de deploy relevante. |

## 8. Conclusão

As ferramentas complementares devem aumentar a cobertura de segurança sem transformar a pipeline em um processo lento e ruidoso. A decisão arquitetural é manter a toolchain principal enxuta e usar ferramentas adicionais de forma progressiva:

1. **Complementares leves** entram primeiro, por terem baixo custo operacional.
2. **Ferramentas profundas** entram sob demanda ou em execuções agendadas.
3. **Ferramentas em avaliação** só entram oficialmente após PoC documentada.

Assim, a pipeline preserva feedback rápido para desenvolvimento diário, mas continua com espaço para análises profundas em momentos de maior risco.

## 9. Bibliografia de Referência

* <a id="ref-1"></a>**ConsenSys Diligence.** *Mythril GitHub Repository*. Disponível em: <https://github.com/ConsenSysDiligence/mythril>
* <a id="ref-2"></a>**Cyfrin.** *Aderyn GitHub Repository*. Disponível em: <https://github.com/Cyfrin/aderyn>
* <a id="ref-3"></a>**Solhint.** *Official Documentation*. Disponível em: <https://protofire.github.io/solhint/>
* <a id="ref-4"></a>**Semgrep.** *Semgrep GitHub Repository*. Disponível em: <https://github.com/semgrep/semgrep>
* <a id="ref-5"></a>**Securify.** *Securify v2.0 GitHub Repository*. Disponível em: <https://github.com/eth-sri/securify2>
* <a id="ref-6"></a>**SonarSource.** *SonarQube Documentation*. Disponível em: <https://docs.sonarsource.com/sonarqube-server/>
* <a id="ref-7"></a>**ZupIT.** *Horusec GitHub Repository*. Disponível em: <https://github.com/ZupIT/horusec>
* <a id="ref-8"></a>**Betterscan CE.** *GitHub Repository*. Disponível em: <https://github.com/marcinguy/betterscan-ce>
* <a id="ref-9"></a>**HuskyCI.** *GitHub Repository*. Disponível em: <https://github.com/globocom/huskyCI>
* <a id="ref-10"></a>**Crytic.** *Medusa GitHub Repository*. Disponível em: <https://github.com/crytic/medusa>
* <a id="ref-11"></a>**a16z.** *Halmos GitHub Repository*. Disponível em: <https://github.com/a16z/halmos>
* <a id="ref-12"></a>**Trail of Bits.** *Manticore GitHub Repository*. Disponível em: <https://github.com/trailofbits/manticore>
* <a id="ref-13"></a>**SmartBugs.** *SmartBugs GitHub Repository*. Disponível em: <https://github.com/smartbugs/smartbugs>
* <a id="ref-14"></a>**Aqua Security.** *Trivy GitHub Repository*. Disponível em: <https://github.com/aquasecurity/trivy>
* <a id="ref-15"></a>**npm Docs.** *npm audit*. Disponível em: <https://docs.npmjs.com/cli/v10/commands/npm-audit>
