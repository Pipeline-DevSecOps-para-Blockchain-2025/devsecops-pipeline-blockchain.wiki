# Detalhamento Técnico: Ferramentas SAST para Solidity

## 1. Slither [[1]](#ref-1)[[2]](#ref-2)[[3]](#ref-3)
O Slither [[1]](#ref-1)[[2]](#ref-2)[[3]](#ref-3), desenvolvido pela **Trail of Bits**, não é apenas um scanner de vulnerabilidades, mas um framework de análise estática multiestágio. Sua superioridade acadêmica e técnica em relação a linters simples (como o Solhint) reside na sua capacidade de converter o código-fonte Solidity em uma **Representação Intermediária (IR)** chamada **SlithIR** [[1]](#ref-1)[[3]](#ref-3).

### 1.1. SlithIR (A Representação Intermediária)
O SlithIR [[1]](#ref-1)[[3]](#ref-3) utiliza uma técnica de **Static Single Assignment (SSA)**.
- **Funcionamento:** O código Solidity é transformado em uma sequência de instruções simplificadas que facilitam a análise de fluxo de dados. Ao contrário do AST (Abstract Syntax Tree) puro, o SlithIR recupera informações semânticas que seriam perdidas em análises superficiais, como heranças complexas, shadowing de variáveis e chamadas de função dinâmicas.
- **Vantagem Acadêmica:** Essa abstração permite que pesquisadores e desenvolvedores implementem análises de fluxo de controle (CFG) e análises de taint de forma agnóstica à sintaxe específica da versão do compilador.

### 1.2. Metodologias de Análise Implementadas
O Slither opera através de três camadas principais de processamento:

1.  **Recuperação de Informações (Information Recovery):** O framework reconstrói a hierarquia de herança do contrato e resolve as dependências de tipos.
2.  **Análise de Fluxo de Dados (Dataflow Analysis):** O Slither rastreia como as informações se movem entre as variáveis. Isso é fundamental para detectar, por exemplo, se uma variável controlada pelo usuário pode influenciar o destino de uma transferência de fundos.
3.  **Detectores:** São algoritmos específicos que percorrem o SlithIR em busca de padrões de vulnerabilidades conhecidas (Ex: *Reentrancy, Uninitialized State Variables, Arbitrary Send*).

### 1.3. Capacidades Operacionais e Ferramental Complementar
A ferramenta expande sua utilidade através de módulos especializados que vão além da simples detecção de bugs:

- **Slither Printers:** Geram representações visuais do contrato. O `call-graph` e o `cfg` (Control Flow Graph) são essenciais em auditorias para entender a superfície de ataque e a lógica de transição de estados.
- **Slither-check-upgradeability:** Uma ferramenta específica para contratos proxy (padrões UUPS ou Transparent), verificando a consistência do layout de memória entre implementações, um ponto crítico em segurança de Smart Contracts modernos.
- **Slither-prop:** Capaz de gerar propriedades de segurança (invariantes) automaticamente para serem usadas em testes de Fuzzing ou Verificação Formal (Echidna).

### 1.4. Integração em Pipelines DevSecOps (Implementação Industrial)
No contexto de uma pipeline de CI/CD, o Slither é posicionado como a primeira linha de defesa devido à sua alta performance e baixo overhead.

#### 1.4.1. Estratégia de Deploy na Pipeline
- **Análise Diferencial:** O Slither permite analisar apenas as mudanças entre commits (delta analysis), o que reduz o tempo de feedback para o desenvolvedor.
- **Configuração de Severidade:** Através do arquivo `slither.config.json`, é possível definir quais detectores devem causar a falha do build (`exit code` diferente de 0). Isso evita que avisos de "estética" ou "otimização de gás" bloqueiem o deploy, focando apenas em vulnerabilidades críticas.
- **Integração Nativa:** Suporta nativamente os compiladores e frameworks mais utilizados (Hardhat, Foundry, Truffle), facilitando a instalação via Docker ou Python venv.

#### 1.4.2. Output e Triagem
Para pipelines modernas, o Slither suporta o formato **SARIF** [[1]](#ref-1)[[2]](#ref-2). Isso permite que os resultados sejam integrados diretamente na aba "Security" do GitHub, facilitando a visualização de vulnerabilidades na mesma interface onde o code review é realizado.

### 1.5. Avaliação Crítica (Pontos Fortes e Limitações)

| Critério Técnico | Avaliação | Justificativa Acadêmica |
| :--- | :--- | :--- |
| **Precisão** | Alta | A análise baseada em SSA reduz significativamente os falsos positivos em comparação com ferramentas baseadas em Regex. |
| **Escalabilidade** | Excelente | Executa análises complexas em segundos, permitindo sua execução em cada `git push`. |
| **Limitação de Contexto** | Presente | Por ser estático, o Slither não consegue prever valores que dependem do estado dinâmico da blockchain no momento da transação (ex: valores de oráculos). |
| **Dependência** | Solc | Altamente dependente da versão correta do compilador Solidity instalada no ambiente de execução. |

---

#### Outros:
*   **Pontos Fortes:**
    *   **Velocidade Extrema:** Ideal para pipelines de CI/CD, executando em segundos.
    *   **Baixo Índice de Falsos Positivos:** Suas heurísticas são muito refinadas.
    *   **Extensibilidade:** Permite a criação de detectores customizados em Python.
    *   **Printers:** Oferece visualizações úteis como gráficos de chamadas (call-graphs) e hierarquia de herança.
    *   **Integração Nativa:** Excelente suporte para frameworks como Hardhat, Foundry e Truffle.
*   **Pontos Fracos:**
    *   **Análise de Superfície:** Por ser puramente estático, pode não detectar erros de lógica complexos que dependem do estado da EVM em tempo de execução.
    *   **Dependência do Compilador:** Requer que o código seja compilável e que a versão do `solc` esteja configurada corretamente.
*   **Documentação e Comunidade:**
    *   Mantido pela **Trail of Bits**.
    *   Documentação excelente e Wiki detalhada sobre cada detector.
    *   *Issues abertas:* Focadas em suporte a novas versões do Solidity e melhorias na integração com Foundry.

## 2. Mythril [[4]](#ref-4)[[5]](#ref-5)
O Mythril [[4]](#ref-4)[[5]](#ref-5), mantido pela **ConsenSys Diligence**, é uma ferramenta de análise de segurança para contratos inteligentes baseada em Execução Simbólica (Symbolic Execution), análise de fluxo de controle e análise de taint. Diferente de scanners baseados em padrões (**AST**), o Mythril não lê apenas o código como um texto; ele tenta "executar" o contrato matematicamente. Ele utiliza a **Laser-EVM** [[4]](#ref-4), uma implementação customizada da Ethereum Virtual Machine, para percorrer os caminhos de execução do bytecode.

### 2.1. Execução Simbólica e SMT Solving
A grande força acadêmica do Mythril reside no uso de provadores de teoremas (**SMT Solvers**), especificamente o **Z3 da Microsoft Research** [[5]](#ref-5).
- **Funcionamento:** Em vez de testar o contrato com valores concretos (ex: `valor = 10`), o Mythril utiliza variáveis simbólicas (`x`). Ele mapeia todas as restrições lógicas do código (ex: `require(x > 100)`) e pergunta ao solver: *"Existe algum valor de x que satisfaça as condições para atingir este comando de autodestruição?"*
- **Vantagem:** Consegue identificar vulnerabilidades que dependem de estados complexos e combinações específicas de variáveis que a análise estática simples (como a do Slither) ignoraria.

### 2.2. Capacidades de Análise e Arquitetura
O Mythril opera diretamente no **EVM Bytecode**, embora possa compilar código Solidity via `solc`. Isso permite que ele analise contratos mesmo sem o código-fonte disponível, diretamente da mainnet.

### 2.2.1. Módulos de Detecção (Checkers)
O Mythril organiza sua busca em módulos especializados:
- **Reentrancy:** Diferente do Slither, que busca o padrão de código, o Mythril tenta encontrar um caminho de execução onde uma chamada externa possa reentrar na função antes que o estado seja atualizado.
- **Transaction Order Dependence (Front-running):** Analisa se a mudança na ordem das transações em um bloco pode alterar o resultado de uma operação crítica.
- **Integer Underflow/Overflow:** Embora menos comum em Solidity 0.8+, é vital para contratos legados e bibliotecas de baixo nível.
- **State Change after External Call:** Detecta violações do padrão *Checks-Effects-Interactions*.

## 2.3. Mythril vs. MythX: A Distinção Operacional
É fundamental para a sua pesquisa distinguir o motor open-source da plataforma comercial:
- **Mythril (Open-Source):** É o motor (CLI) que você integrará na pipeline. Ele é potente, mas consome recursos locais e tem limitações de profundidade de busca para evitar o problema de "explosão de caminhos".
- **MythX (SaaS):** É uma API de nuvem que utiliza o Mythril junto com outros motores (Fuzzing e Verificação Estática). Para uma pipeline DevSecOps de baixo custo ou soberana, o foco deve ser o Mythril local via Docker.

Observação: Mythril deixou de ser mantido pela ConsenSys, restando sobretudo a versão open source.

## 2.4. Integração em Pipelines DevSecOps

### 2.4.1. O Desafio da "Explosão de Caminhos" (Path Explosion)
Academicamente, a execução simbólica sofre com a escala. Quanto mais complexo o contrato, mais caminhos possíveis existem.
- **Mitigação na Pipeline:** O Mythril possui um parâmetro de profundidade de busca (`--max-depth`) e tempo limite (`--execution-timeout`). Em uma pipeline CI/CD, esses valores devem ser calibrados para evitar que o build dure horas.

### 2.4.2. Implementação Técnica
- **Input:** Aceita arquivos `.sol` ou bytecode bruto.
- **Output:** Suporta formatos JSON e **SARIF** [[4]](#ref-4), permitindo a integração com o painel de segurança do GitHub (GitHub Code Scanning), assim como o Slither.
- **Dockerização:** A forma recomendada de uso em pipelines (ex: GitHub Actions ou GitLab CI) é através da imagem oficial `mythril/myth`, o que garante que o solver Z3 e as dependências da Laser-EVM estejam isolados.

## 5. Avaliação Crítica (Análise Comparativa)

| Critério Técnico | Avaliação | Justificativa Acadêmica |
| :--- | :--- | :--- |
| **Poder de Detecção** | Muito Alto | Identifica erros de lógica profunda que dependem da manipulação do estado da EVM. |
| **Falsos Positivos** | Moderado | Pode gerar alertas para caminhos que são matematicamente possíveis, mas economicamente inviáveis ou bloqueados por outras camadas. |
| **Performance** | Baixa | A execução simbólica é intensiva em CPU e memória. Não é ideal para execução em cada "save", mas sim em cada "Pull Request". |
| **Análise de Bytecode** | Nativa | Único entre os três que pode analisar o código compilado final, garantindo que o que será deployado é o que foi testado. |

Outros:

*   **Pontos Fortes:**
    *   **Profundidade de Análise:** Consegue detectar vulnerabilidades complexas como Reentrancy, Integer Overflows (em versões antigas) e dependência de timestamp de forma mais precisa que o Slither.
    *   **Análise de Bytecode:** Pode analisar contratos já implantados na mainnet sem acesso ao código-fonte.
    *   **Integração com SMT Solvers:** Usa lógica matemática para provar se um estado vulnerável é alcançável.
*   **Pontos Fracos:**
    *   **Lentidão:** O processo de execução simbólica é custoso. Em pipelines, pode causar *timeouts* em contratos grandes.
    *   **Falsos Positivos/Caminhos Inalcançáveis:** Pode reportar caminhos que, na prática, são impossíveis de serem executados devido a restrições de gás ou lógica de negócio.
    *   **Consumo de Recursos:** Exige mais CPU e memória que o Slither.
*   **Documentação e Comunidade:**
    *   Mantido pela **ConsenSys Diligence**.
    *   Documentação técnica robusta, mas a curva de aprendizado para entender os relatórios de "Symbolic Execution" é maior.
    *   *Issues abertas:* Muitos relatos de performance em contratos que usam bibliotecas grandes (ex: OpenZeppelin).

---

# Sugestão de Preenchimento para a Matriz de Decisão (Issue #4)

| Critério | Slither | Mythril | SmartBugs |
| :--- | :--- | :--- | :--- |
| **Tipo de Análise** | Estática (AST/CFG) | Execução Simbólica | Framework de Orquestração |
| **Velocidade** | Muito Alta | Média/Baixa | Baixa (devido ao Docker) |
| **Facilidade CI/CD** | Excelente (Plug & Play) | Moderada (Requer ajuste de tempo) | Moderada (Requer Docker) |
| **Falsos Positivos** | Baixo | Moderado | Depende da ferramenta usada |
| **Profundidade** | Superficial/Intermediária | Profunda | Variável |
| **Uso Recomendado** | **Obrigatório** em cada commit | **Recomendado** em PRs para Main | **Opcional** para auditoria completa |

---

# Recomendação para a Pipeline

Para o projeto, a recomendação técnica é:

1.  **Slither [[1]](#ref-1)[[2]](#ref-2)[[3]](#ref-3) como o "Gatekeeper" principal:** Deve rodar em todo `push`. Se o Slither falhar, a pipeline para imediatamente.
2.  **Mythril [[4]](#ref-4)[[5]](#ref-5) como análise de profundidade:** Deve ser configurado para rodar apenas quando houver um *Pull Request* para a branch `main` ou `develop`, com um limite de tempo (timeout) de 10-15 minutos para não travar o fluxo.
3.  **SmartBugs para Auditoria:** Não utilizá-lo na pipeline diária, mas sim como uma ferramenta de "Sanity Check" mensal ou antes de um deploy em produção, para comparar resultados entre diversas ferramentas.

## Bibliografia de Referência

* <a id="ref-1"></a>**[1] Building Secure Contracts.** *Slither Documentation*. Disponível em: <https://secure-contracts.com/program-analysis/slither/docs/src/>
* <a id="ref-2"></a>**[2] crytic/slither.** *GitHub Repository*. Disponível em: <https://github.com/crytic/slither>
* <a id="ref-3"></a>**[3] Feist, J.; Grieco, G.; Groce, A. (2019).** *Slither: A Static Analysis Framework for Smart Contracts*. DOI: <https://doi.org/10.1109/WETSEB.2019.00008>
* <a id="ref-4"></a>**[4] ConsenSys Diligence.** *Mythril GitHub Repository*. Disponível em: <https://github.com/ConsenSysDiligence/mythril>
* <a id="ref-5"></a>**[5] Microsoft Research.** *Z3*. Disponível em: <https://www.microsoft.com/en-us/research/project/z3-3/>
