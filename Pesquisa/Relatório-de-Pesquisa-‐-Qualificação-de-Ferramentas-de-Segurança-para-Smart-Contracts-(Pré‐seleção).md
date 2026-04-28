## Índice

1. [Resumo Executivo](#resumo-executivo)
2. [Metodologia](#metodologia)
3. [Análise SAST](#análise-sast-static-application-security-testing)
4. [Análise DAST](#análise-dast-dynamic-application-security-testing)
5. [Análise SCA](#análise-sca-software-composition-analysis)
6. [Ferramentas Complementares](#ferramentas-complementares)
7. [Atualização: Ferramentas em Avaliação](#atualização-ferramentas-em-avaliação)
8. [Recomendações Finais](#recomendações-finais)

---
# Relatório de Pesquisa - Qualificação de Ferramentas de Segurança para Smart Contracts

## Resumo Executivo

Este relatório apresenta uma análise abrangente de ferramentas pré-selecionadas de segurança para testes, com foco em soluções para análise estática (SAST), análise dinâmica (DAST) e análise de composição de software (SCA).

### Principais Resultados

- **Total de ferramentas analisadas**: 84
- **Ferramentas pré-selecionadas para toolchain principal obrigatória**: 3
- **Ferramentas complementares, sob demanda ou em avaliação**: 15

> **Atualização de decisão sobre Mythril:** após revisão da maturidade operacional da ferramenta para uso contínuo em CI/CD, o **Mythril deixou de ser recomendado como gate obrigatório da toolchain principal**. Ele permanece registrado como ferramenta **complementar/sob demanda**, útil para análise simbólica, investigação de bytecode, contratos já implantados e PRs de alto risco. O motivo principal é que a execução simbólica é computacionalmente cara, sofre com explosão de caminhos e pode gerar falsos positivos ou atrasos excessivos quando executada em todo Pull Request.

> **Atualização sobre novas ferramentas em avaliação:** foram adicionadas as ferramentas **Aderyn**, **Medusa** e **Halmos** ao radar técnico do projeto. Elas ainda **não entram na toolchain principal obrigatória**. Aderyn será avaliada como complemento SAST, Medusa como complemento DAST/fuzzing e Halmos como verificação simbólica/formal complementar. A análise detalhada foi registrada em [Análise das Ferramentas em Avaliação - Aderyn, Medusa e Halmos](https://github.com/Pipeline-DevSecOps-para-Blockchain-2025/devsecops-pipeline-blockchain/wiki/An%C3%A1lise-das-Ferramentas-em-Avalia%C3%A7%C3%A3o---Aderyn%2C-Medusa-e-Halmos).

### A tabela com os dados de todas as ferramentas

[Qualificação de Ferramentas de Mercado - Sheets](https://docs.google.com/spreadsheets/d/1A3YjpMJ7eNVRLu2vxVZcxbZUbcm7A-0m/edit?gid=1316685982#gid=1316685982)

### Recomendações Principais

- **SAST**: Slither
- **DAST (Fuzzing / Property-Based Testing)**: Echidna
- **DAST (Fuzzing)**: Foundry Fuzzing
- **SCA**: Solução Customizada
- **Análise simbólica complementar / sob demanda**: Mythril
- **DAST (Análise Simbólica / Concólica) em avaliação futura**: Manticore

#### Ferramentas Complementares
- **SAST**: Securify v2.0, Semgrep, SonarQube, Horusec, Betterscan CE (Community Edition), HuskyCI, Solhint, Aderyn, Mythril e Framework de Detecção baseado em GPT/LLM
- **DAST / simbólica em avaliação**: Mythril, Manticore, Medusa e Halmos
- **SCA**: NPM Audit, Trivy

### Próximos Passos

As ferramentas selecionadas devem passar por uma fase de Prova de Conceito (PoC) para validação prática em ambiente de desenvolvimento de smart contracts. Para Aderyn, Medusa e Halmos, a PoC deve comparar cobertura, tempo de execução, falsos positivos, integração com CI e qualidade dos relatórios antes de qualquer decisão de adoção.

---
## Metodologia

### Critérios de Avaliação

A avaliação das ferramentas foi realizada com base nos seguintes critérios:

1. **Relevância para Blockchain**: Capacidade de analisar smart contracts e detectar vulnerabilidades específicas do ecossistema blockchain
2. **Licenciamento**: Preferência por soluções open source ou com modelos de licenciamento flexíveis
3. **Comunidade Ativa**: Presença de comunidade ativa de desenvolvedores e usuários

### Processo de Classificação

Cada ferramenta foi classificada em uma das seguintes categorias:

- **Pré-selecionado**: Ferramentas que atendem aos critérios principais e são recomendadas para a toolchain principal
- **Ferramenta Complementar**: Ferramentas que oferecem funcionalidades específicas ou complementares
- **Descartado**: Ferramentas que não atendem aos critérios mínimos ou apresentam limitações significativas

---
## Análise SAST (Static Application Security Testing)

A análise estática de código é fundamental para identificar vulnerabilidades em smart contracts durante o desenvolvimento. As ferramentas SAST analisam o código fonte sem executá-lo, detectando padrões de código inseguro e vulnerabilidades conhecidas.

### Critérios de Avaliação SAST

- Suporte específico para Solidity e linguagens de smart contracts
- Se a ferramente é Opensource
- O quanto ativo é a comunidade.

### Ferramentas SAST Pré-selecionadas

> **Nota:** nesta tabela, "pré-selecionado" não significa necessariamente "gate obrigatório". Após a revisão, o Slither permanece como ferramenta SAST principal, enquanto o Mythril foi reclassificado para análise simbólica complementar/sob demanda.

| Ferramenta | Características | Vantagem Principal | Desvantagem Principal |
|----------|----------|----------|----------|
| **Mythril** | **Categoria**: Análise simbólica complementar / sob demanda <br/> **Relevância**: Alta para bytecode e caminhos complexos <br/> **Open Source**: Sim <br/> **Comunidade**: Sim, pouco ativa <br/> **Licença**: Apache-2.0 | Excelente em análise simbólica para encontrar casos de borda e investigar bytecode. | Não recomendado como gate obrigatório: execução pesada, risco de explosão de caminhos, falsos positivos e maior latência em PRs. |
| **Slither** | **Categoria**: SAST <br/> **Relevância**: Altíssima <br/> **Open Source**: Sim <br/> **Comunidade**: Sim, muito ativa <br/> **Licença**: AGPL-3.0 | Padrão da indústria, maior cobertura de vulnerabilidades Solidity. | Pode ser lento em projetos muito grandes; requer Python. |

### Ferramentas SAST em Avaliação

| Ferramenta | Características | Vantagem Principal | Desvantagem Principal |
|----------|----------|----------|----------|
| **Aderyn** | **Categoria**: SAST / Análise Estática de Smart Contracts <br/> **Relevância**: Alta para Solidity <br/> **Open Source**: Sim <br/> **Comunidade**: Sim, ativa <br/> **Licença**: GPL-3.0 | Integração simples com projetos Foundry/Hardhat, geração de relatórios em Markdown/JSON/SARIF e suporte a uso em IDE/CI. | Ainda precisa ser comparada com Slither em cobertura, falsos positivos, maturidade dos detectores e aderência aos padrões do projeto. |

> **Status:** Aderyn entra como possibilidade de complemento SAST, não como substituto do Slither e não como gate obrigatório nesta fase. A análise detalhada está registrada em [Análise das Ferramentas em Avaliação - Aderyn, Medusa e Halmos](https://github.com/Pipeline-DevSecOps-para-Blockchain-2025/devsecops-pipeline-blockchain/wiki/An%C3%A1lise-das-Ferramentas-em-Avalia%C3%A7%C3%A3o---Aderyn%2C-Medusa-e-Halmos).

### Análise Detalhada das Ferramentas SAST

#### 1. Slither

**Observações Adicionais:**
Slither é amplamente considerada a ferramenta SAST mais poderosa e completa para contratos inteligentes Solidity. Ela converte o código em uma representação intermediária (SlithIR) para realizar uma análise profunda, o que permite encontrar vulnerabilidades complexas que outras ferramentas podem não detectar. Sua integração com frameworks como Hardhat e Truffle (o projeto Truffle foi arquivado) é um grande diferencial.

**Recomendação de Uso:**
Adequada para integração em pipelines open source. Suporte da comunidade disponível. Integrar no processo de desenvolvimento (pre-commit hooks).

---

#### 2. Mythril

**Observações Adicionais:**
Mythril é uma ferramenta de análise de segurança para bytecode da EVM. Ela utiliza execução simbólica, uma técnica poderosa de DAST, para explorar os possíveis caminhos de execução de um contrato e detectar vulnerabilidades que dependem do estado do contrato.

**Recomendação de Uso:**
Não integrar como etapa obrigatória em todo Pull Request. Utilizar de forma complementar, manual, noturna ou em PRs de alto risco, especialmente quando houver necessidade de investigar bytecode final, contratos já implantados ou caminhos simbólicos complexos. Essa mudança evita que a pipeline diária fique lenta ou instável por causa de explosão de caminhos e falsos positivos.

---

### Ferramentas SAST Descartadas

As seguintes ferramentas foram avaliadas mas não atenderam aos critérios de seleção:

| Ferramenta | Principais Vantagens | Principais Desvantagens |
|------------|---------------------|------------------------|
| **Securify** | Análise formal e precisa com base acadêmica forte. | Desenvolvimento parece menos ativo; mais difícil de integrar. |
| **Brakeman** | Ótima para ecossistema (Ruby e Ruby on Rail). | Não analisa Solidity. |
| **SmartCheck** | Foi uma das primeiras ferramentas de SAST para Solidity a ganhar popularidade e ajudou a definir o campo. | Ele analisa o seu código, não a versão das suas dependências. Segundo, o projeto está efetivamente abandonado. |
| **SpotBugs** | Ótima para ecossistema (Java). | Não analisa Solidity. |
| **Bandit** | Ótima para ecossistema (Python). | Não analisa Solidity. |
| **Cppcheck** | Ótima para ecossistema (C/C++). | Não analisa Solidity. |
| **NET Security Guard** | Ótima para ecossistema (.Net). | Incompatível com Solidity/EVM |
| **Agnitio** | É uma ferramenta de nicho útil para equipes de resposta a incidentes e analistas de malware. | Incompatível com Solidity/EVM |
| **APIsecurity.io Security Audit** | É uma excelente ferramenta para garantir que a "superfície de contato" de uma API RESTful seja segura desde a fase de design. | Incompatível com Solidity/EVM |
| **Automated Security Helper (ASH)** | É uma ferramenta útil para equipes de DevOps/SRE que precisam automatizar a verificação da postura de segurança de sua infraestrutura na nuvem da AWS. | Incompatível com Solidity/EVM |
| **Bearer CLI** | É ótima para identificar como dados sensíveis (PII, chaves de API) são manuseados e se podem vazar em logs, APIs externas, etc., em linguagens suportadas. | Incompatível com Solidity/EVM |
| **clj-holmes** | Ótima para ecossistema (Clojure). | Incompatível com Solidity/EVM |
| **Dawnscanner** | Ótima para ecossistema (Ruby e Ruby on Rail). | Incompatível com Solidity/EVM |
| **Enlightn** | Ótima para ecossistema (Laravel PHP). | Incompatível com Solidity/EVM |
| **FindSecBugs** | Ótima para ecossistema (Java). | Incompatível com Solidity/EVM |
| **Flawfinder** | Ótima para ecossistema (C/C++). | Incompatível com Solidity/EVM |
| **GolangCI-Lint** | Ótima para ecossistema (Go). | Incompatível com Solidity/EVM |
| **Graudit** | Por ser baseado em grep, pode ser estendido com novas assinaturas para qualquer linguagem baseada em texto. | A análise baseada em texto/regex é propensa a um número altíssimo de falsos positivos e negativos. |
| **HCL AppScan CodeSweep - GitHub Action / IDE** | Oferece uma integração muito simples para desenvolvedores que já utilizam GitHub Actions ou IDEs como VS Code, para as linguagens suportadas. | De acordo com sua documentação, a ferramenta suporta linguagens como Java, C#, .NET, Python e Node.js, mas não há menção ou suporte para Solidity, tornando-a inútil para o nosso caso de uso. |
| **Insider CLI** | uma ferramenta útil para uma verificação rápida de vulnerabilidades web e mobile conhecidas. | Incompatível com Solidity/EVM |
| **nodejsscan** | Ótima para ecossistema (Node.js). | Incompatível com Solidity/EVM |
| **phpcs-security-audit** | Ótima para ecossistema (PHP). | Incompatível com Solidity/EVM |
| **Progpilot** | Ótima para ecossistema (PHP). | Incompatível com Solidity/EVM |
| **Psalm** | Ótima para ecossistema (PHP). | Incompatível com Solidity/EVM |
| **PVS-Studio** | Análise Profunda para C++/C#/Java: | Incompatível com Solidity/EVM |
| **Pyre** | Ótima para ecossistema (Python). | Incompatível com Solidity/EVM |
| **Security Code Scan** | Ótima para ecossistema (.Net). | Incompatível com Solidity/EVM |
| **ShiftLeft Scan** | Oferece uma maneira muito rápida de obter uma análise de segurança abrangente para projetos que usam linguagens populares como Java, Python, Go, etc. | Incompatível com Solidity/EVM |
| **SonarCloud** | Ideal para equipes que querem uma plataforma de análise poderosa sem o custo de gerenciamento de infraestrutura. Integração perfeita com GitHub, Bitbucket, etc. | Incompatível com Solidity/EVM |
| **VisualCodeGrepper (VCG)** | É conceitualmente simples de entender, pois opera como um "grep" com foco em segurança. | O projeto não recebe atualizações há muitos anos. Além disso, sua abordagem baseada em regex, assim como a do Graudit, é incapaz de entender o contexto do código, levando a uma taxa altíssima de falsos positivos/negativos e à incapacidade de detectar vulnerabilidades lógicas complexas. |
| **Sonar.cxx (Plugin)** | Análise de Alta Qualidade para C++; Ótima para ecossistema (C/C++ e Objective-C). | Incompatível com Solidity/EVM |
| **AuditHub** | O maior atrativo é a conveniência. Em vez de configurar, integrar e manter múltiplas ferramentas open-source (Slither, Echidna, Mythril), o AuditHub oferece uma solução "plug-and-play". | Por ser uma solução comercial e de código fechado, você não tem visibilidade total sobre como as análises são feitas, quais versões das ferramentas base (se houver) estão sendo usadas, ou como o motor de "IA" realmente funciona. Além disso, a dependência de um fornecedor terceiro e os custos associados podem ser um fator limitante. |
| **MythX** | A combinação de múltiplas técnicas de análise em um único serviço permite que o MythX detecte uma gama mais ampla e profunda de vulnerabilidades do que qualquer ferramenta individual. | O serviço não funciona mais, além de ter caráter fechado e pago (com plano gratuito limitado). |
| **HoneyBadger** | A detecção de contratos fraudulentos é um problema de segurança relevante no ecossistema. A ferramenta aplica análise simbólica para encontrar caminhos de código que parecem ser "isca". | O principal problema é que esta ferramenta não serve para auditar a segurança do *seu próprio* código em desenvolvimento. Ela foi projetada para analisar contratos de terceiros em busca de características de fraude. Além disso, como as outras ferramentas de pesquisa, o projeto está inativo. |
| **Vandal** | A abordagem de descompilação permite uma análise mais estrutural e menos propensa a erros do que a simples correspondência de padrões no bytecode. É uma técnica poderosa. | Vandal é um framework de pesquisa, não uma ferramenta de produção "plug-and-play". Não é mantido e sua complexidade o torna inadequado para integração direta em um pipeline de CI/CD em comparação com alternativas modernas. |
| **OSTE Meta Scanner** | Para um ambiente com muitas linguagens e ferramentas, um orquestrador pode, em teoria, simplificar o processo de escaneamento. | Abstração Desnecessária e Baixa Atividade |
| **purpleteam** | Resolve o problema de como integrar scanners DAST de web, que são tradicionalmente difíceis de automatizar, em um fluxo de CI/CD moderno. | O problema fundamental é que ele automatiza a execução de ferramentas que já determinamos estarem fora do nosso escopo. Ele não interage com ferramentas de análise de smart contracts como Echidna ou Mythril. |


#### Motivos de Descarte

- **Comunidade inativa**: 5 ferramenta(s)
- **Baixa relevância para blockchain**: 31 ferramenta(s)
- **Ferramenta descontinuada**: 2 ferramenta(s)
- **Licenciamento restritivo**: 4 ferramenta(s)


## Análise DAST (Dynamic Application Security Testing)

A análise dinâmica testa smart contracts em tempo de execução, simulando ataques e condições adversas. Para smart contracts, duas abordagens principais são utilizadas: fuzzing e análise simbólica.

### Critérios de Avaliação DAST

- Suporte específico para Solidity e linguagens de smart contracts
- Se o projeto é Open source
- O quanto ativo é a comunidade.

### Fuzzing

O fuzzing gera automaticamente entradas aleatórias ou semi-aleatórias para testar o comportamento do smart contract sob condições inesperadas.

### Ferramentas de Fuzzing Identificadas

| Ferramenta | Características | Vantagem Principal | Desvantagem Principal |
|----------|----------|----------|----------|
| **Echidna** | **Categoria**: DAST (Fuzzing / Property-Based Testing) <br/> **Relevância**: Altíssima <br/> **Open Source**: Sim <br/> **Comunidade**: Sim, muito ativa <br/> **Licença**: AGPL-3.0 | Ferramenta de fuzzing poderosa e agnóstica de framework. | Curva de aprendizado para escrever testes de propriedade. |
| **Foundry Fuzzing** | **Categoria**: DAST (Fuzzing) <br/> **Relevância**: Altíssima <br/> **Open Source**: Sim <br/> **Comunidade**: Sim, muito ativa <br/> **Licença**: Apache-2.0 / MIT | Perfeitamente integrado ao framework Foundry. | Embora poderoso, ele é mais focado em testes de fuzz "sem estado" ou com estado simples. |
| **Medusa** | **Categoria**: DAST / Fuzzing de Smart Contracts em avaliação <br/> **Relevância**: Alta para Solidity/EVM <br/> **Open Source**: Sim <br/> **Comunidade**: Sim, ativa <br/> **Licença**: AGPL-3.0 | Fuzzing paralelo e guiado por cobertura, com potencial para campanhas mais escaláveis. | Precisa de PoC para validar maturidade operacional, tempo de execução, cobertura e esforço de configuração no projeto. |


### Análise Simbólica

A análise simbólica explora sistematicamente os caminhos de execução do smart contract, utilizando símbolos matemáticos para representar entradas.

<!-- Manticore, Mythril, HoneyBadger, ConFuzzius, Conkas? -->
| Ferramenta | Características | Vantagem Principal | Desvantagem Principal |
|----------|----------|----------|----------|
| Manticore | **Categoria Principal**: DAST (Análise Simbólica / Concólica) <br>**Relevância para Blockchain**: Altíssima<br>**Open Source**: Sim<br>**Licença**: AGPL-3.0<br>**Comunidade Ativa**: Sim<br> | **Flexibilidade e Poder**: Por ser uma API Python, permite a criação de scripts de análise altamente personalizados. É possível programar cenários de ataque complexos, verificar propriedades customizadas e explorar interações entre múltiplos contratos de forma que ferramentas mais simples não conseguem. | **Complexidade e Curva de Aprendizagem**: Manticore não é uma ferramenta para iniciantes. Seu uso eficaz exige que o usuário escreva scripts Python e tenha um bom entendimento de como a execução simbólica funciona. A barreira de entrada é significativamente maior do que a do Mythril. |
| Mythril |**Categoria Principal**: DAST (Análise Simbólica / Execução Simbólica) complementar<br>**Relevância para Blockchain**: Alta para casos específicos<br>**Open Source**: Sim<br>**Licença**: Apache-2.0<br>**Comunidade Ativa**: Média<br> | **Análise Profunda e Independente do Compilador**: Por analisar o bytecode, Mythril pode encontrar vulnerabilidades que podem ser obscurecidas no código-fonte ou até mesmo introduzidas pelo compilador. Sua abordagem matemática pode provar a existência de uma vulnerabilidade em um caminho de código específico. | **Performance e "Explosão de Estados"**: A execução simbólica é computacionalmente cara. Em contratos grandes e complexos, o número de caminhos a serem explorados pode "explodir", fazendo com que a análise seja muito lenta ou nunca termine. Por isso, não deve ser usada como gate obrigatório da pipeline principal. |
| Halmos | **Categoria Principal**: Verificação Simbólica / Formal Verification complementar<br>**Relevância para Blockchain**: Alta para propriedades críticas em Solidity/EVM<br>**Open Source**: Sim<br>**Licença**: AGPL-3.0<br>**Comunidade Ativa**: Moderada/ativa<br> | **Reuso de testes existentes**: Permite reaproveitar testes Solidity/Foundry como especificações simbólicas, reduzindo o esforço de entrada em verificação formal. | **Custo e limitação de execução simbólica**: Pode exigir ajustes de bounds, solvers e triagem especializada; não deve ser tratado como DAST principal nem gate diário sem validação prévia. |

> **Status:** Medusa e Halmos entram como ferramentas em avaliação. Medusa deve ser comparada com Foundry/Echidna em campanhas de fuzzing; Halmos deve ser avaliada em funções críticas e invariantes sensíveis, como camada complementar de verificação simbólica.

### Análise Detalhada das Ferramentas DAST

#### 1. Echidna

**Observações Adicionais:**
Echidna é um fuzzer de contrato inteligente avançado, projetado para realizar testes baseados em propriedades. Em vez de apenas enviar dados aleatórios, ele permite que o desenvolvedor defina invariantes (propriedades que devem ser sempre verdadeiras). A ferramenta então tenta, de forma inteligente, encontrar uma sequência de transações que quebre essas propriedades.

**Recomendação de Uso:**
Adequada para integração em pipelines open source. Suporte da comunidade disponível. Utilizar em ambiente de testes antes do deploy.

---
#### 2. Foundry Fuzzing

**Observações Adicionais:**
O fuzzing do Foundry não é uma ferramenta separada, mas uma funcionalidade profundamente integrada ao seu executor de testes, `forge test`.

**Recomendação de Uso:**
Adequada para integração em pipelines open source. Suporte da comunidade disponível. Utilizar em ambiente de testes antes do deploy.

---
#### 3. Manticore

**Observações Adicionais:**
Manticore é um motor de execução simbólica de binários. Diferente do Mythril, que é mais uma "ferramenta de apertar o botão", Manticore é um **framework** programável em Python. Sua principal vantagem é o uso de **execução concólica** (concreta + simbólica), que combina a exploração de caminhos com entradas reais e simbólicas. Isso permite contornar algumas limitações da execução simbólica pura (como a explosão de estados) e realizar análises muito mais customizadas e profundas.

**Recomendação de Uso:**
Mythril é um ponto de partida melhor e mais simples para avaliar o valor da análise simbólica no nosso pipeline. Manticore deve ser considerado como uma ferramenta "nível especialista" para ser adotada em uma fase posterior, quando a equipe já tiver maturidade com DAST e precisar resolver problemas de análise muito específicos que as ferramentas mais simples não conseguem.

---
#### 4. Mythril

**Observações Adicionais:**
Mythril é uma ferramenta de análise de segurança que opera no bytecode da EVM, não no código-fonte Solidity. Ela utiliza execução simbólica para explorar matematicamente os caminhos que a execução de um contrato pode tomar. Ao fazer isso, ela procura por padrões de código que correspondem a vulnerabilidades conhecidas, como reentrância, integer overflows/underflows, delegação de chamadas desprotegida, entre outras.

**Recomendação de Uso:**
Mythril representa uma abordagem de análise fundamentalmente diferente e complementar ao SAST e ao Fuzzing. Após revisão, ele **não deve ser tratado como ferramenta principal obrigatória da pipeline**, mas sim como recurso sob demanda para validar hipóteses específicas, analisar bytecode e complementar o Slither em cenários de maior risco. A ferramenta continua relevante para pesquisa e auditoria, mas sua execução em todo PR pode aumentar o tempo de feedback e gerar ruído operacional.

---
### Ferramentas DAST Descartadas

| Ferramenta | Principais Vantagens | Principais Desvantagens |
|------------|---------------------|------------------------|
| **Harvey** | Em teoria, sua abordagem guiada pode ser mais eficiente para descobrir vulnerabilidades do que o fuzzing puramente aleatório, pois foca a energia em explorar novos caminhos de código em vez de testar repetidamente os mesmos caminhos óbvios. | Harvey é um protótipo de pesquisa, não uma ferramenta de produção mantida. O repositório está parado há anos. |
| **OWASP ZAP** | É uma ferramenta extremamente poderosa, flexível e extensível para qualquer tipo de teste de segurança em aplicações web e APIs. | ZAP "fala" HTTP/HTTPS e procura por vulnerabilidades web. Ele não tem a capacidade de interagir com um smart contract via RPC, entender a ABI, ou detectar vulnerabilidades específicas da EVM como reentrância ou integer overflow. |
| **Nikto** | Ótimo para uma verificação inicial da "saúde" de um servidor web, identificando problemas óbvios de configuração. | Nikto testa a configuração do servidor HTTP, o que é completamente irrelevante para a segurança da lógica interna de um smart contract na EVM. |
| **Arachni** | Excelentes para testar aplicações web/HTTP. | Não entendem o protocolo da EVM ou smart contracts. |
| **Nuclei** | Poderoso para varreduras baseadas em templates (ex: APIs de nós). | Não analisa a lógica interna de um smart contract. |
| **Wapiti** | É uma ferramenta de linha de comando relativamente simples de usar para obter uma visão geral rápida de possíveis vulnerabilidades em um site ou aplicação web. | A ferramenta "fala" o idioma da web (HTTP/HTTPS) e procura por vulnerabilidades de web. Ela não tem nenhuma capacidade de interagir com a EVM, entender a ABI de um contrato ou detectar as classes de vulnerabilidades específicas de smart contracts. |
| **Grabber** | Por ser extremamente simples, era rápido e não tinha dependências complexas. | Falha em todos os critérios relevantes. É uma ferramenta de segurança web (escopo errado), está completamente inativa e abandonada (falha no critério de "comunidade ativa") e suas capacidades de detecção são muito limitadas em comparação com ferramentas modernas. |
| **Skipfish** | Foi uma ferramenta de ponta, capaz de realizar milhares de requisições por segundo e de renderizar o mapa do site de forma interativa. | Assim como os outros, é uma ferramenta legada que não recebe mais desenvolvimento ou suporte. |
| **Ratproxy** | Sua natureza passiva era ideal para encontrar problemas em ambientes de produção sem o risco de causar instabilidade. | É um projeto abandonado. |
| **CI Fuzz CLI** | De acordo com informações levatadas no site e github: Simplifica a adoção de fuzzing para encontrar bugs de memória (buffer overflows, use-after-free) e crashes em linguagens compiladas. | Incompatível com Solidity/EVM |
| **GoLismero** | Quando ativo, era útil por consolidar os resultados de vários scanners de nicho em uma única visão. | O projeto está abandonado |
| **Conkas** | oi uma ferramenta importante no início do desenvolvimento de ferramentas de segurança para Ethereum, contribuindo para a popularização da análise simbólica como método de detecção. | O repositório não é mantido há anos, o que significa que a ferramenta não suporta opcodes recentes da EVM, não contém detectores para novas classes de vulnerabilidades e não é compatível com ambientes de desenvolvimento modernos. |
| **ConFuzzius** | A combinação de técnicas é academicamente muito interessante e, em teoria, mais eficiente para encontrar bugs profundos do que o fuzzing puramente aleatório. | ConFuzzius foi o resultado de um projeto de pesquisa, não uma ferramenta construída para produção. Como tal, não é mantido, é difícil de configurar e não é robusto o suficiente para ser integrado em um pipeline de CI/CD. |
| **sFuzz** | A pesquisa por trás do sFuzz focou em como tornar o fuzzing guiado mais rápido, o que é um desafio importante na área. | Assim como as outras ferramentas acadêmicas, sFuzz não é um produto mantido. É um artefato de pesquisa que demonstra um conceito, mas não é adequado para uso prático e contínuo em um ambiente de desenvolvimento. |
| **Osiris** | Em sua época, oferecia uma análise mais aprofundada para bugs de aritmética do que outras ferramentas genéricas, o que era muito valioso antes do Solidity 0.8.0, que mitigou esses problemas nativamente. | Assim como outras ferramentas acadêmicas, Osiris não é um produto mantido e não é robusto o suficiente para produção. Além disso, seu foco principal (bugs de inteiros) tornou-se menos crítico com as versões modernas do compilador Solidity. |
| **Maian** | A categorização clara e o foco em encontrar contratos que podiam vazar ou bloquear fundos foram uma contribuição importante para a análise de segurança. | Maian é um artefato de pesquisa, não uma ferramenta de produção. Não é mantido, é difícil de instalar e usar, e suas capacidades foram absorvidas e aprimoradas por ferramentas modernas. |
| **Oyente** | Oyente provou que a análise simbólica era uma técnica viável e eficaz para encontrar bugs em smart contracts. Seu impacto na comunidade de segurança e pesquisa é imenso. | A ferramenta não é mantida há muitos anos. Ela não suporta as versões do Solidity e opcodes da EVM pós-Byzantium (de ~2017). Isso a torna incapaz de analisar praticamente qualquer contrato moderno. Além disso, é conhecida por ter uma alta taxa de falsos positivos em comparação com os padrões atuais. |
| **ContractFuzzer** | Introduziu a ideia de testar dinamicamente os contratos com entradas semi-aleatórias como um método eficaz para encontrar bugs, uma abordagem que evoluiu significativamente desde então. | ContractFuzzer representa a primeira geração de fuzzing. As ferramentas modernas como Echidna e Foundry Fuzz usam property-based fuzzing, que é um paradigma muito mais poderoso. Em vez de apenas procurar por crashes, elas verificam se o contrato viola *regras de negócio* (invariantes) definidas pelo desenvolvedor, o que é infinitamente mais eficaz para encontrar bugs de lógica complexos. |


#### Motivos de Descarte

- **Comunidade inativa**: 13 ferramenta(s)
- **Baixa relevância para blockchain**: 10 ferramenta(s)
- **Ferramenta descontinuada**: 2 ferramenta(s)
- **Licenciamento restritivo**: 1 ferramenta(s)


## Análise SCA (Software Composition Analysis)

A análise de composição de software identifica vulnerabilidades em dependências e bibliotecas de terceiros utilizadas pelos smart contracts.

### Desafios Específicos para Smart Contracts

- Ecossistema de bibliotecas específico (OpenZeppelin, etc.)
- Dependências em linguagens específicas para Solidity
- Verificação de contratos importados e herdados
<!-- <-- - Análise de upgradability patterns -->

### Recomendação: Solução Customizada

Devido às características específicas do ecossistema de smart contracts, **recomenda-se o desenvolvimento de uma solução SCA customizada** que contemple:

1. **Análise de Dependências Solidity**: Verificação automática de bibliotecas importadas
2. **Base de Vulnerabilidades Blockchain**: Integração com bases específicas (ConsenSys Diligence, etc.)
3. **Verificação de Contratos Herdados**: Análise de inheritance chains
4. **Auditoria de Upgradability**: Verificação de padrões de upgrade seguros

### Justificativa Técnica

Embora algumas ferramentas SCA tenham sido identificadas, elas apresentam limitações significativas para o contexto de smart contracts:

### Ferramentas SCA Avaliadas

| Ferramenta | Características | Vantagem Principal | Desvantagem Principal |
|----------|----------|----------|----------|
| **Solução Customizada** | **Categoria**: SCA <br/> **Relevância**: Altíssima <br/> **Open Source**: Não aplicável <br/> **Comunidade**: Não aplicável <br/> **Licença**: Custom (Livre para uso não-comercial) | Adaptado exatamente às nossas necessidades. | Requer desenvolvimento e manutenção de uma base de vulnerabilidades. |

### Componentes da Solução Customizada

1. **Parser de Dependências**: Análise automática de imports e using statements
2. **Base de Vulnerabilidades**: Integração com:
   - SWC Registry (Smart Contract Weakness Classification)
   - ConsenSys Diligence Database
   - OpenZeppelin Security Advisories
3. **Verificador de Versões**: Checagem de versões desatualizadas de bibliotecas
4. **Análise de Licenças**: Verificação de compatibilidade de licenças

### Ferramentas SCA Descartadas

| Ferramenta | Principais Vantagens | Principais Desvantagens |
|------------|---------------------|------------------------|
| **Snyk** | Para aplicações Node.js, Python, Java, etc., o Snyk é extremamente eficaz, rápido e fácil de integrar no CI/CD, oferecendo correções acionáveis. | Ele não tem a capacidade de analisar o código Solidity dentro do pacote `@openzeppelin/contracts` e dizer: "Esta versão do `ERC721.sol` é vulnerável a reentrância". |
| **Dependabot** | Para repositórios no GitHub, é a forma mais fácil e "sem atrito" de se manter atualizado e seguro em relação a vulnerabilidades em dependências de ecossistemas suportados. | A mesma limitação do Snyk se aplica aqui. O Dependabot fará um ótimo trabalho mantendo o `hardhat`, `ethers` e outras dependências de desenvolvimento seguras, mas ele não tem um banco de dados de vulnerabilidades para o código Solidity dentro de pacotes como `@openzeppelin/contracts`. |
| **OWASP Dependency-Check** | É uma solução robusta e gratuita para projetos em Java, .NET, Ruby, Python, entre outros, que dependem do ecossistema de CVEs. | O modelo de vulnerabilidades de Solidity não se baseia em CVEs ou na NVD. As falhas são específicas do domínio da EVM e são catalogadas em locais como o SWC Registry. |
| **Retire.js** | É muito bom no que faz, sendo uma ferramenta leve e eficaz para proteger a camada de apresentação de uma dApp. | A análise que o Retire.js faz é para o código JavaScript que roda no navegador do usuário. Não tem nenhuma conexão ou relevância para a segurança do código Solidity que é executado na EVM. |
| **Safety 2** | Ótima para ecossistema (Python). | A ferramenta é construída para o ecossistema Python (PyPI) e não tem nenhuma funcionalidade para analisar dependências de Solidity ou interagir com o ecossistema de smart contracts. |
| **Sonatype Nexus Lifecycle** | Para as empresas que a utilizam, oferece um controle extremamente granular sobre quais componentes de código aberto podem ser usados, com base em políticas de segurança, licença e qualidade. | Falha em dois critérios fundamentais. Primeiramente, **não é uma ferramenta open source**, o que vai contra um requisito central da nossa pesquisa. Em segundo lugar, seu ecossistema de análise é focado em pacotes de software tradicionais e suas respectivas bases de vulnerabilidades (CVEs), não tendo suporte para a análise de dependências de smart contracts Solidity. |
| **Dependency-Track** | É uma excelente ferramenta para ter uma visão unificada e contínua do inventário de componentes de software de uma organização e seus riscos associados. | Dependency-Track **não gera** o SBOM, ele o consome. Para usá-lo, você primeiro precisaria de uma outra ferramenta SCA capaz de analisar seu projeto Solidity e gerar um SBOM preciso. |
| **OSS Index** | Uma das fontes de dados mais completas sobre vulnerabilidades em pacotes de software de código aberto, alimentando muitas outras ferramentas de SCA. | Nosso objetivo é encontrar uma ferramenta de *análise* para integrar em nosso pipeline. O OSS Index é a *fonte de dados* que uma ferramenta utilizaria. Além disso, seu conteúdo é focado em ecossistemas tradicionais e não em vulnerabilidades de contratos Solidity.. |
| **Mend Bolt** | Oferece uma maneira rápida de adicionar SCA a projetos no GitHub/Azure para as linguagens suportadas. | Assim como o Snyk e o Sonatype, é uma solução focada em ecossistemas de software tradicionais. |
| **Local PHP Security Checker** | Ótima para ecossistema (PHP). | A ferramenta é construída para o ecossistema PHP (usando o Composer como gerenciador de pacotes) e não tem nenhuma funcionalidade para analisar dependências de Solidity ou interagir com o ecossistema de smart contracts. |
| **LunaTrace by LunaSec** | Tenta ir além de simplesmente listar CVEs, oferecendo mais insights para ajudar na triagem. | Assim como Snyk, NPM Audit e Dependabot, sua análise se limita a linguagens de programação maiores e de uso geral. |
| **Horusec (realiza auditoria de dependências)** | Oferece um dashboard centralizado para visualizar os resultados de diferentes tipos de análise de segurança. | O módulo de SCA do Horusec enfrenta o mesmo problema de todas as outras ferramentas genéricas: ele foi construído para analisar manifestos de pacotes como `package.json` e `pom.xml`. Ele não possui um analisador ou uma base de dados de vulnerabilidades para as dependências de contratos Solidity. |


#### Motivos de Descarte

- **Baixa relevância para blockchain**: 12 ferramenta(s)
- **Licenciamento restritivo**: 4 ferramenta(s)


## Ferramentas Complementares

Além das ferramentas principais de SAST, DAST e SCA, foram identificadas ferramentas complementares que oferecem funcionalidades específicas ou suporte adicional ao processo de desenvolvimento seguro de smart contracts.

O detalhamento consolidado das ferramentas complementares por categoria está registrado em [Documentação das Ferramentas Complementares - SAST, DAST e SCA](Documentação%20das%20Ferramentas%20Complementares%20-%20SAST,%20DAST%20e%20SCA.md).

### Categorias de Ferramentas Complementares

- **Ferramentas de Auditoria**: Suporte ao processo de auditoria manual
- **Utilitários de Desenvolvimento**: IDEs, plugins e extensões
- **Ferramentas de Monitoramento**: Monitoramento em tempo real de contratos deployados
- **Frameworks de Teste**: Bibliotecas especializadas em testes de segurança

### Atualização: Ferramentas em Avaliação

Além das ferramentas complementares já registradas, foram adicionadas três ferramentas modernas ao radar técnico do projeto. Esta inclusão tem caráter de **avaliação**, não de adoção final.

| Ferramenta | Categoria | Papel Proposto | Ação |
|----------|----------|----------|----------|
| **Aderyn** | SAST | Complementar Slither em análise estática Solidity, relatórios e uso em IDE/CI. | Executar PoC comparando cobertura, falsos positivos e relatórios. |
| **Medusa** | DAST / Fuzzing | Complementar Foundry/Echidna em fuzzing EVM, especialmente em campanhas escaláveis. | Executar PoC comparando tempo, cobertura e achados. |
| **Halmos** | Verificação simbólica / formal | Reaproveitar testes Solidity/Foundry como especificações simbólicas para propriedades críticas. | Avaliar em funções sensíveis e invariantes de alto impacto. |

Documento detalhado: [Análise das Ferramentas em Avaliação - Aderyn, Medusa e Halmos](https://github.com/Pipeline-DevSecOps-para-Blockchain-2025/devsecops-pipeline-blockchain/wiki/An%C3%A1lise-das-Ferramentas-em-Avalia%C3%A7%C3%A3o---Aderyn%2C-Medusa-e-Halmos).

### Ferramentas Complementares Identificadas

| Ferramenta | Características | Vantagem Principal | Desvantagem Principal |
|----------|----------|----------|----------|
| **Sec-helpers** | **Categoria**: Coleção de Scripts <br/> **Relevância**: Nenhuma <br/> **Open Source**: Sim <br/> **Comunidade**: Não <br/> **Licença**: Unlicense | Alguns scripts podem ser úteis para um pentester em uma tarefa específica. | Não foi projetado para ser uma ferramenta de análise automatizada para ser integrada em um pipeline de CI/CD | Parece ser uma coleção pessoal de scripts, não um projeto comunitário. |
| **Securify v2.0** | **Categoria**: SAST <br/> **Relevância**: Altíssima <br/> **Open Source**: Sim <br/> **Comunidade**: Não <br/> **Licença**: Apache-2.0 | Capaz de provar formalmente segurança de certas propriedades com regras em Datalog; possui boa precisão e baixo custo computacional. | Atualizações escassas; suporte limitado a versões novas do Solidity; pode gerar falsos positivos e requer contratos “flattened” (sem imports). | Ferramenta acadêmica sólida, ainda relevante em auditorias, mas não recebe updates constantes. Ideal para uso em pipelines de research ou validação de segurança de contratos legados. |
| **Semgrep** | **Categoria**: SAST <br/> **Relevância**: Média <br/> **Open Source**: Sim <br/> **Comunidade**: Sim, muito ativa <br/> **Licença**: LGPL-2.1 | Motor de regras extremamente rápido, customizável e moderno. | Menos detectores Solidity "out-of-the-box" que o Slither. | Sua principal força é a facilidade de escrever regras customizadas em um formato similar ao próprio código-fonte. Ele não faz uma análise profunda de fluxo de dados ou representação intermediária como o Slither, mas é excelente para encontrar "maus cheiros" (code smells), padrões de código inseguros e para reforçar guias de estilo de forma muito eficiente no pipeline de CI/CD. |
| **SonarQube** | **Categoria**: SAST <br/> **Relevância**: Baixa <br/> **Open Source**: Sim <br/> **Comunidade**: Sim, muito ativa <br/> **Licença**: LGPL-3.0 | Plataforma de qualidade de código completa com plugins de segurança. | Requer um plugin comunitário para Solidity; pode ser pesado de rodar. | A comunidade é ativa apenas para plataforma em geral e não para o ecossistema Solidity específico. Dependeriamos de plugins não Oficiais |
| **Horusec** | **Categoria**: SAST <br/> **Relevância**: Média <br/> **Open Source**: Sim <br/> **Comunidade**: Sim, muito ativa <br/> **Licença**: Apache-2.0 | Simplifica a execução de múltiplos scanners em um projeto com diversas linguagens, unificando a saída e a gestão dos resultados. | Camada de abstração desnecessária; É melhor integrar as ferramentas escolhidas diretamente em nosso CI/CD para ter controle total sobre suas versões, configurações e saídas. | Horusec é uma ferramenta de orquestração de segurança de código aberto que busca e identifica vulnerabilidades. Ele não possui seu próprio motor de análise, mas sim integra e executa uma variedade de outras ferramentas SAST (como Slither, Bandit, etc.) e centraliza os resultados em um único dashboard. |
| **Betterscan CE (Community Edition)** | **Categoria**: SAST <br/> **Relevância**: Média <br/> **Open Source**: Sim <br/> **Comunidade**: Sim, pouco ativa <br/> **Licença**: Apache-2.0 | Não possui análise própria, mas pode ser configurado para executar ferramentas que suportam Solidity; Permite rodar múltiplos scanners com um único comando, o que pode ser conveniente para projetos poliglota. | Usar um orquestrador neste estágio nos distanciaria do controle fino da configuração, da análise detalhada da saída e da compreensão das nuances de cada ferramenta individual. | Betterscan CE é uma ferramenta que age como um "wrapper" ou orquestrador. Ela simplifica a execução de um conjunto de outras ferramentas de análise de código (como Semgrep, Gitleaks, Trivy) e ajuda a agregar os resultados. |
| **HuskyCI** | **Categoria**: SAST <br/> **Relevância**: Média <br/> **Open Source**: Sim <br/> **Comunidade**: Sim, pouco ativa <br/> **Licença**: Apache-2.0 | Permite que uma equipe de segurança gerencie a análise de múltiplos repositórios e linguagens a partir de um único ponto. | Similar ao Horusec e Betterscan, nosso objetivo é qualificar as ferramentas-fonte. | HuskyCI é uma plataforma open-source que orquestra a execução de vários linters e ferramentas de segurança em projetos. Poder ser em conjunto com o gitleaks para encontrar chaves expostas. |
| **Solhint** | **Categoria**: SAST - Linter <br/> **Relevância**: Altíssima <br/> **Open Source**: Sim <br/> **Comunidade**: Sim, muito ativa <br/> **Licença**: MIT | Uma ferramenta indispensável para manter a qualidade e a higiene do código. | Seu propósito é diferente. Ele não foi projetado para verificar se a versão do `@openzeppelin/contracts` que você está usando tem uma vulnerabilidade conhecida.
| **Framework de Detecção baseado em GPT/LLM** | **Categoria**: SAST (Análise via IA) <br/> **Relevância**: Altíssima <br/> **Open Source**: Não Aplicável <br/> **Comunidade**: Sim, muito ativa <br/> **Licença**: Não Aplicável | Diferente de scanners baseados em regras, um LLM pode, teoricamente, "entender" a intenção do código e encontrar falhas de lógica de negócio. Além disso, ele pode explicar a vulnerabilidade e sugerir correções de forma muito mais clara e contextualizada. | Esta tecnologia ainda está em sua infância para este caso de uso. Os LLMs podem "alucinar" e reportar falsos positivos com alta confiança, ou deixar passar vulnerabilidades óbvias (falsos negativos). A natureza não-determinística dos modelos torna difícil garantir resultados consistentes, o que é um problema para a integração em um pipeline de CI/CD que exige confiança e repetibilidade. | Esta categoria não se refere a uma única ferramenta, mas à abordagem emergente de usar Modelos de Linguagem Grandes (LLMs), como a tecnologia por trás do GPT-4, para analisar código Solidity em busca de vulnerabilidades. |
| **NPM Audit** | **Categoria**: SCA <br/> **Relevância**: Baixa <br/> **Open Source**: Sim <br/> **Comunidade**: Sim, muito ativa <br/> **Licença**: Artistic-2.0 | Por ser nativo do NPM, não requer instalação adicional e é trivial de executar. É uma primeira linha de defesa essencial para qualquer projeto baseado em Node.js. | Este é o ponto crucial. `npm audit` pode dizer se a sua versão do `hardhat` ou `ethers` tem uma vulnerabilidade JavaScript, o que é útil para a segurança do seu *ambiente de desenvolvimento*. No entanto, ele não tem conhecimento sobre o *código Solidity* dentro de pacotes como `@openzeppelin/contracts`. | Ferramenta integrado ao NPM |
| **Trivy** | **Categoria**: SCA <br/> **Relevância**: Nenhuma <br/> **Open Source**: Sim <br/> **Comunidade**: Sim, muito ativa <br/> **Licença**: Apache-2.0 | É extremamente fácil de instalar e usar, oferece resultados muito rápidos e suporta uma vasta gama de gerenciadores de pacotes e sistemas operacionais, tornando-se um padrão para a segurança de Cloud Native. | O universo do Trivy é o de pacotes de software tradicionais e suas respectivas bases de vulnerabilidades (NVD, CVEs). | Nenhuma |

### Análise das Ferramentas Complementares

#### SAST


---
#### 1. Securify v2.0

**Observações Adicionais:**
Scanner de segurança SAST, originado de pesquisa acadêmica, que utiliza princípios de verificação formal para analisar bytecode EVM com alta precisão e baixos falsos positivos.

**Recomendação de Uso:**
O projeto está abandonado, sem manutenção há vários anos, o que o torna incompatível com versões recentes do Solidity e um risco inaceitável para integração.

---

#### 2. Semgrep

**Observações Adicionais:**
Semgrep é um motor de análise estática extremamente rápido, leve e flexível. Sua principal força é a facilidade de escrever regras customizadas em um formato similar ao próprio código-fonte. Ele não faz uma análise profunda de fluxo de dados ou representação intermediária como o Slither, mas é excelente para encontrar "maus cheiros" (code smells), padrões de código inseguros e para reforçar guias de estilo de forma muito eficiente no pipeline de CI/CD.

**Recomendação de Uso:**
Semgrep pode ser um excelente "primeiro filtro" no CI/CD para verificações rápidas e customizadas, enquanto Slither realiza a análise de segurança profunda. A PoC deve avaliar seu valor como um linter de segurança rápido.

---

#### 3. SonarQube

**Observações Adicionais:**
SonarQube é uma plataforma robusta e consolidada para análise contínua da qualidade de código. Ele vai além do SAST, cobrindo métricas de complexidade, duplicação de código, cobertura de testes e "code smells". É uma solução poderosa para times que trabalham com múltiplas linguagens suportadas oficialmente (Java, C#, Python, etc.), centralizando a análise em um único dashboard.

**Recomendação de Uso:**
A falta de suporte nativo e a dependência de plugins de terceiros com manutenção incerta violam nossos critérios de "comunidade ativa" e confiabilidade. Embora SonarQube seja excelente em seu domínio, ele não é a ferramenta certa para análise de segurança de ponta em Solidity. O esforço para manter um plugin de terceiros funcional supera os benefícios em comparação com o uso de ferramentas dedicadas como Slither.

---

#### 4. Horusec

**Observações Adicionais:**
Horusec é uma ferramenta de orquestração de segurança de código aberto que busca e identifica vulnerabilidades. Ele não possui seu próprio motor de análise, mas sim integra e executa uma variedade de outras ferramentas SAST (como Slither, Bandit, etc.) e centraliza os resultados em um único dashboard.

**Recomendação de Uso:**
O objetivo do nosso projeto é justamente escolher as ferramentas que o Horusec executa por baixo dos panos. Adicioná-lo ao processo seria criar uma dependência desnecessária e perder a flexibilidade de configurar a ferramenta base (ex: Slither) com a granularidade que precisamos. Vamos focar em integrar as ferramentas-fonte diretamente.

---

#### 5. Betterscan CE (Community Edition)

**Observações Adicionais:**
Betterscan CE é uma ferramenta que age como um "wrapper" ou orquestrador. Ela simplifica a execução de um conjunto de outras ferramentas de análise de código (como Semgrep, Gitleaks, Trivy) e ajuda a agregar os resultados.

**Recomendação de Uso:**
Para a fase de qualificação e PoC, é fundamental trabalhar diretamente com as ferramentas de análise. A introdução de um orquestrador agora é prematura e contraproducente.

---
#### 6. HuskyCI

**Observações Adicionais:**
HuskyCI é uma plataforma open-source que orquestra a execução de vários linters e ferramentas de segurança em projetos. Ele é projetado para ser uma solução centralizada para análise estática em um ambiente de CI/CD.

**Recomendação de Uso:**
 É mais eficiente e flexível para o nosso projeto integrar as ferramentas de Solidity escolhidas diretamente no nosso pipeline de GitHub Actions ou Jenkins.

---




#### SAST - Linter

#### 1. Solhint

**Observações Adicionais:**
Solhint é um linter de análise estática para Solidity. Seu objetivo é impor regras de estilo de código e melhores práticas de segurança. Ele analisa o *seu* código em busca de padrões problemáticos (ex: `avoid-tx-origin`, `not-rely-on-time`), mas **não realiza análise de composição de software (SCA)**. Ele não verifica as versões das suas dependências importadas.

**Recomendação de Uso:**
É uma ferramenta que devemos absolutamente considerar para o nosso pipeline, mas ela não compete nem resolve o problema de SCA.

---


#### SAST (Análise via IA)

#### 1. Framework de Detecção baseado em GPT/LLM

**Observações Adicionais:**
Esta categoria não se refere a uma única ferramenta, mas à abordagem emergente de usar Modelos de Linguagem Grandes (LLMs), como a tecnologia por trás do GPT-4, para analisar código Solidity em busca de vulnerabilidades. A ideia é que, ao ser treinado com vastos repositórios de código, documentação e relatórios de auditoria, o modelo possa identificar padrões de vulnerabilidade complexos, incluindo bugs de lógica de negócio que as ferramentas tradicionais podem não encontrar.

**Recomendação de Uso:**
A tecnologia é promissora demais para ser ignorada, mas imatura demais para ser confiável como um pilar de segurança automatizado. Atualmente, seu melhor uso é como uma **ferramenta de assistência para auditores humanos**, ajudando a acelerar a revisão, mas não a substituindo. Devemos acompanhar de perto o desenvolvimento de ferramentas nesta área.

---





#### Coleção de Scripts
#### 1. Sec-helpers

**Observações Adicionais:**
Este repositório não é uma ferramenta de software unificada, mas sim uma coleção de scripts e utilitários (em bash, python, etc.) que podem ser úteis para um profissional de segurança em diversas tarefas manuais de penetration testing.

**Recomendação de Uso:**
Totalmente inadequado para o nosso objetivo de qualificar ferramentas de análise automatizada.

---

#### SCA
#### 1. NPM Audit

**Observações Adicionais:**
`npm audit` é um comando integrado ao Node Package Manager (NPM) que escaneia o `package.json` de um projeto para identificar vulnerabilidades conhecidas nas dependências JavaScript. Ele compara as versões dos pacotes utilizados com a base de dados de vulnerabilidades do GitHub.

**Recomendação de Uso:**
Embora seja uma boa prática usá-lo para proteger o ferramental de desenvolvimento JavaScript, ele não resolve o problema de analisar a segurança das dependências de contratos inteligentes.

---
#### 2. Trivy

**Observações Adicionais:**
Trivy é um scanner de vulnerabilidades abrangente, simples e muito rápido. Seus principais casos de uso são:
1.  **Escaneamento de Imagens de Container**: Encontrar vulnerabilidades (CVEs) em pacotes de sistemas operacionais (como Alpine, Debian, Ubuntu).
2.  **Análise de Composição de Software (SCA)**: Encontrar vulnerabilidades em dependências de aplicações (ex: `package.json` para Node.js, `requirements.txt` para Python).
3.  **Escaneamento de "Infraestrutura como Código" (IaC)**: Encontrar configurações inseguras em arquivos do Terraform, Dockerfiles, etc.

**Recomendação de Uso:**
As recomendações para usar o Trivy em uma pipeline de blockchain giram em torno de aplicar as práticas de segurança de contêineres e código, visto que o Trivy é uma ferramenta de DevSecOps abrangente, mas não específica para a lógica de contratos inteligentes de blockchain. O foco do Trivy é na segurança dos componentes subjacentes que executam a solução de blockchain.

---

### Recomendações de Uso

As ferramentas complementares devem ser utilizadas conforme necessidades específicas do projeto:

- **Para Auditoria**: Utilizar durante revisões de código e auditorias formais
- **Para Desenvolvimento**: Integrar no ambiente de desenvolvimento para feedback contínuo
- **Para Monitoramento**: Implementar em contratos de produção para detecção de anomalias
- **Para Testes**: Incorporar em suítes de testes automatizados

## Recomendações Finais

Com base na análise abrangente das ferramentas de segurança disponíveis, apresentamos as seguintes recomendações para implementação de uma toolchain de segurança robusta para desenvolvimento de smart contracts.

### Toolchain Principal Recomendada

A toolchain principal foi selecionada para fornecer cobertura abrangente de segurança com foco em eficiência e integração:

### Ferramentas da Toolchain Principal

| Ferramenta | Características | Vantagem Principal | Desvantagem Principal |
|----------|----------|----------|----------|
| **Slither** | **Categoria**: SAST <br/> **Relevância**: Altíssima <br/> **Open Source**: Sim <br/> **Comunidade**: Sim, muito ativa <br/> **Licença**: AGPL-3.0 | Padrão da indústria, maior cobertura de vulnerabilidades Solidity. | Pode ser lento em projetos muito grandes; requer Python. |
| **Echidna** | **Categoria**: DAST (Fuzzing / Property-Based Testing) <br/> **Relevância**: Altíssima <br/> **Open Source**: Sim <br/> **Comunidade**: Sim, muito ativa <br/> **Licença**: AGPL-3.0 | Ferramenta de fuzzing poderosa e agnóstica de framework. | Curva de aprendizado para escrever testes de propriedade. |
| **Foundry Fuzzing** | **Categoria**: DAST (Fuzzing) <br/> **Relevância**: Altíssima <br/> **Open Source**: Sim <br/> **Comunidade**: Sim, muito ativa <br/> **Licença**: Apache-2.0 / MIT | Integrado ao framework Foundry e adequado para feedback rápido. | Menos especializado em campanhas longas de invariantes do que Echidna. |

> **Nota de atualização:** Mythril e Manticore não fazem mais parte da toolchain principal obrigatória. Mythril fica como ferramenta complementar/sob demanda para análise simbólica e bytecode; Manticore fica como possibilidade futura de análise especializada, sem adoção neste momento.

> **Nota sobre ferramentas recém-adicionadas:** Aderyn, Medusa e Halmos foram registradas como ferramentas em avaliação. Elas não alteram a toolchain principal recomendada nesta versão do relatório. A decisão de adoção deve ocorrer somente após PoC documentada, com comparação contra Slither, Foundry Fuzzing e Echidna.

#### Análise Individual das Ferramentas

##### 1. Slither (SAST)

**Justificativa da Seleção:**
Atende aos critérios de pré-seleção estabelecidos. Solução open source com flexibilidade de customização. Comunidade ativa garantindo suporte e atualizações.

**Papel na Toolchain:**
Análise estática de código durante o desenvolvimento, integrada ao pipeline de CI/CD para detecção precoce de vulnerabilidades.

**Integração Recomendada:**
Integrar como pre-commit hook e step obrigatório no pipeline de CI/CD. Configurar para bloquear merges com vulnerabilidades críticas.

**Configuração Inicial:**
Configuração inicial recomendada baseada nas melhores práticas para Slither. Ajustar regras conforme padrões de codificação da equipe.

---

##### 2. Mythril (SAST / DAST)

**Justificativa da Seleção:**
Atende parcialmente aos critérios de pré-seleção por oferecer análise simbólica e inspeção de bytecode, mas foi reclassificado para uso complementar. A ferramenta continua útil para auditoria e investigação profunda, porém não deve compor o gate obrigatório da pipeline principal.

**Papel na Toolchain:**
Análise sob demanda para bytecode, contratos já implantados, caminhos simbólicos complexos e PRs de alto risco.

**Integração Recomendada:**
Não integrar como pre-commit hook nem como step obrigatório em todo Pull Request. Executar manualmente, em jobs agendados (*nightly*) ou sob demanda quando a equipe de segurança identificar necessidade.

**Configuração Inicial:**
Configurar limites de profundidade e timeout para evitar execuções longas. Os resultados devem ser revisados manualmente antes de qualquer bloqueio de entrega.

---

##### 3. Echidna (DAST (Fuzzing / Property-Based Testing))

**Justificativa da Seleção:**
Atende aos critérios de pré-seleção estabelecidos. Solução open source com flexibilidade de customização. Comunidade ativa garantindo suporte e atualizações.

**Papel na Toolchain:**
Análise dinâmica em ambiente de teste, simulando ataques e condições adversas antes do deploy em produção.

**Integração Recomendada:**
Executar em ambiente de staging antes de cada deploy. Integrar com testes automatizados para validação contínua.

**Configuração Inicial:**
Configuração inicial recomendada baseada nas melhores práticas para Echidna. Ajustar regras conforme padrões de codificação da equipe.

---

##### 4. Manticore (Possibilidade futura / análise especializada)

**Justificativa da Seleção:**
Não compõe a toolchain principal neste momento. Apesar de ser tecnicamente poderoso, exige maior maturidade em execução simbólica/concólica e tende a demandar scripts e análise especializada.

**Papel na Toolchain:**
Possibilidade futura para cenários específicos de auditoria ou pesquisa, caso a equipe precise de análises customizadas que não sejam atendidas por Foundry, Echidna, Slither ou Mythril sob demanda.

**Integração Recomendada:**
Não integrar na pipeline oficial neste momento. Reavaliar apenas após análise dedicada de custo operacional, maturidade da ferramenta e benefício real para os contratos do projeto.

**Configuração Inicial:**
Sem configuração inicial recomendada para a fase atual. Manter como item de estudo futuro.

---

#### Análise de Cobertura

A toolchain selecionada oferece:

 **Análise Estática (SAST)**: Cobertura durante desenvolvimento
 **Análise Dinâmica (DAST)**: Cobertura em tempo de execução
 **Análise de Composição (SCA)**: Solução customizada necessária

### Ferramentas Complementares

As seguintes ferramentas foram identificadas como complementares à toolchain principal, oferecendo funcionalidades especializadas:

Além de Solhint e Trivy, permanecem no radar técnico as ferramentas **Aderyn**, **Medusa** e **Halmos**, classificadas como candidatas em avaliação. Elas devem ser tratadas como possibilidades futuras e não como recomendações finais de implementação.

### Ferramentas Complementares Recomendadas

| Ferramenta | Categoria | Relevância | Open Source | Comunidade | Licença | Vantagem Principal | Desvantagem Principal | Observações |
|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| **Solhint** | SAST - Linter | Altíssima | Sim | Sim, muito ativa | MIT | uma ferramenta indispensável para manter a qualidade e a higiene do código. | Seu propósito é diferente. Ele não foi projetado para verificar se a versão do `@openzeppelin/contracts` que você está usando tem uma vulnerabilidade conhecida. | Solhint é um linter de análise estática para Solidity. |
| **Trivy** | SCA | Nenhuma | Sim | Sim, muito ativa | Apache-2.0 | É extremamente fácil de instalar e usar, oferece resultados muito rápidos e suporta uma vasta gama de gerenciadores de pacotes e sistemas operacionais, tornando-se um padrão para a segurança de Cloud Native. | O universo do Trivy é o de pacotes de software tradicionais e suas respectivas bases de vulnerabilidades (NVD, CVEs). | Nenhuma |

#### Estratégia de Implementação Complementar

**Solhint**
- **Função Específica**: uma ferramenta indispensável para manter a qualidade e a higiene do código.
- **Cenário de Uso**: Solhint é um linter de análise estática para Solidity.
- **Prioridade**: Média

**Trivy**
- **Função Específica**: É extremamente fácil de instalar e usar, oferece resultados muito rápidos e suporta uma vasta gama de gerenciadores de pacotes e sistemas operacionais, tornando-se um padrão para a segurança de Cloud Native.
- **Cenário de Uso**: Utilizar quando é extremamente fácil de instalar e usar, oferece resultados muito rápidos e suporta uma vasta gama de gerenciadores de pacotes e sistemas operacionais, tornando-se um padrão para a segurança de cloud native.
- **Prioridade**: Média

### Solução SCA Customizada

#### Necessidade Identificada

As ferramentas SCA disponíveis têm baixa relevância para smart contracts. Recomenda-se desenvolver uma solução específica para o ecossistema blockchain.

#### Especificação da Solução Customizada

**Componentes Principais:**

1. **Analisador de Dependências Solidity**
   - Parser de imports e using statements
   - Mapeamento de bibliotecas utilizadas
   - Verificação de versões e compatibilidade

2. **Base de Vulnerabilidades Blockchain**
   - Integração com SWC Registry
   - ConsenSys Diligence Database
   - OpenZeppelin Security Advisories
   - Atualizações automáticas de vulnerabilidades

3. **Verificador de Contratos Herdados**
   - Análise de inheritance chains
   - Verificação de overrides seguros
   - Detecção de diamond problem

4. **Auditoria de Upgradability**
   - Verificação de padrões proxy seguros
   - Análise de storage layout conflicts
   - Validação de upgrade paths

#### Arquitetura Técnica

**Fluxo de Processamento:**
1. Source Code Analysis → Dependency Mapper → Vulnerability Scanner
2. Vulnerability Scanner → Risk Assessment → Remediation Suggestions
3. Risk Assessment → Report Generator

#### Cronograma de Desenvolvimento

- **Fase 1 (4-6 semanas)**: Desenvolvimento do parser e mapeador de dependências
- **Fase 2 (3-4 semanas)**: Integração com bases de vulnerabilidades
- **Fase 3 (2-3 semanas)**: Implementação do verificador de herança
- **Fase 4 (3-4 semanas)**: Desenvolvimento do módulo de upgradability
- **Fase 5 (2 semanas)**: Testes e refinamentos

### Estratégia de Implementação

#### Abordagem Faseada

**Fase 1: Implementação Core (Semanas 1-4)**
- Configuração das ferramentas SAST principais
- Setup básico de integração CI/CD
- Treinamento inicial da equipe

**Fase 2: Expansão DAST (Semanas 5-8)**
- Implementação de ferramentas de análise dinâmica
- Configuração de ambientes de teste
- Desenvolvimento de casos de teste automatizados

**Fase 3: Solução SCA (Semanas 9-16)**
- Desenvolvimento da solução SCA customizada
- Integração com ferramentas existentes
- Testes de validação

**Fase 4: Ferramentas Complementares (Semanas 17-20)**
- Implementação de ferramentas secundárias
- Otimização de workflows
- Documentação e treinamento avançado

#### Recursos Necessários

- **Equipe Técnica**: 2-3 desenvolvedores sênior
- **DevOps**: 1 especialista em CI/CD
- **Segurança**: 1 especialista em smart contracts
- **Infraestrutura**: Ambientes de desenvolvimento e teste

#### Critérios de Sucesso

- Redução de 80% no tempo de detecção de vulnerabilidades
- Cobertura de 95% dos tipos de vulnerabilidade conhecidos
- Integração completa no pipeline de desenvolvimento
- Zero falsos negativos em vulnerabilidades críticas
