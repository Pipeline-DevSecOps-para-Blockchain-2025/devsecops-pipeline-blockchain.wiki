## Índice

1. [Resumo Executivo](#resumo-executivo)
2. [Metodologia](#metodologia)
3. [Análise SAST](#análise-sast)
4. [Análise DAST](#análise-dast)
5. [Análise SCA](#análise-sca)
6. [Ferramentas Complementares](#ferramentas-complementares)
7. [Recomendações Finais](#recomendações-finais)

---
# Relatório de Pesquisa - Qualificação de Ferramentas de Segurança para Smart Contracts

## Resumo Executivo

Este relatório apresenta uma análise abrangente de ferramentas pré-selecionadas de segurança para testes, com foco em soluções para análise estática (SAST), análise dinâmica (DAST) e análise de composição de software (SCA).

### Principais Resultados

- **Total de ferramentas analisadas**: 84
- **Ferramentas pré-selecionadas para toolchain principal**: 6
- **Ferramentas complementares identificadas**: 11
### A tabela com os dados

[Qualificação de Ferramentas de Mercado - Sheets](https://docs.google.com/spreadsheets/d/1A3YjpMJ7eNVRLu2vxVZcxbZUbcm7A-0m/edit?gid=1316685982#gid=1316685982)

### Recomendações Principais

- **SAST**: Slither
- **SAST / DAST**: Mythril
- **DAST (Fuzzing / Property-Based Testing)**: Echidna
- **DAST (Fuzzing)**: Foundry Fuzzing
- **DAST (Análise Simbólica / Concólica)**: Manticore
- **SCA**: Solução Customizada


### Próximos Passos

As ferramentas selecionadas devem passar por uma fase de Prova de Conceito (PoC) para validação prática em ambiente de desenvolvimento de smart contracts.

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

| Ferramenta | Características | Vantagem Principal | Desvantagem Principal |
|----------|----------|----------|----------|
| **Mythril** | Categoria: SAST / DAST <br/> Relevância: Altíssima <br/> Open Source: Sim <br/> Comunidade: Sim, pouco ativa <br/> Licença: Apache-2.0 | Excelente em análise simbólica para encontrar casos de borda. | Menos focado em SAST puro; comunidade menos ativa que Slither. |
| **Slither** | Categoria: SAST <br/> Relevância: Altíssima <br/> Open Source: Sim <br/> Comunidade: Sim, muito ativa <br/> Licença: AGPL-3.0 | Padrão da indústria, maior cobertura de vulnerabilidades Solidity. | Pode ser lento em projetos muito grandes; requer Python. |

### Análise Detalhada das Ferramentas SAST

#### 1. Slither

**Categoria**: SAST
**Relevância Blockchain**: Altíssima
**Licenciamento**: AGPL-3.0

**Principais Vantagens:**
Padrão da indústria, maior cobertura de vulnerabilidades Solidity.

**Principais Limitações:**
Pode ser lento em projetos muito grandes; requer Python.

**Observações Adicionais:**
Slither é amplamente considerada a ferramenta SAST mais poderosa e completa para contratos inteligentes Solidity. Ela converte o código em uma representação intermediária (SlithIR) para realizar uma análise profunda, o que permite encontrar vulnerabilidades complexas que outras ferramentas podem não detectar. Sua integração com frameworks como Hardhat e Truffle ( O projeto Truffle foi arquivado) é um grande diferencial.

**Recomendação de Uso:**
Adequada para integração em pipelines open source. Suporte da comunidade disponível. Integrar no processo de desenvolvimento (pre-commit hooks).

---

#### 2. Mythril

**Categoria**: SAST / DAST
**Relevância Blockchain**: Altíssima
**Licenciamento**: Apache-2.0

**Principais Vantagens:**
Excelente em análise simbólica para encontrar casos de borda.

**Principais Limitações:**
Menos focado em SAST puro; comunidade menos ativa que Slither.

**Observações Adicionais:**
Mythril é uma ferramenta de análise de segurança para bytecode da EVM. Ela utiliza execução simbólica, uma técnica poderosa de DAST, para explorar os possíveis caminhos de execução de um contrato e detectar vulnerabilidades que dependem do estado do contrato.

**Recomendação de Uso:**
Adequada para integração em pipelines open source. Suporte da comunidade disponível. Integrar no processo de desenvolvimento (pre-commit hooks). Utilizar em ambiente de testes antes do deploy.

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
- Se a ferramente é Opensource
- O quanto ativo é a comunidade.

### Fuzzing

O fuzzing gera automaticamente entradas aleatórias ou semi-aleatórias para testar o comportamento do smart contract sob condições inesperadas.

### Ferramentas de Fuzzing Identificadas

| Ferramenta | Características | Vantagem Principal | Desvantagem Principal |
|----------|----------|----------|----------|
| **CI Fuzz CLI** | Categoria: DAST (Fuzzing) <br/> Relevância: Nenhuma <br/> Open Source: Inf. não encontado <br/> Comunidade: Inf. não Encontrado <br/> Licença: Not specified | De acordo com informações levatadas no site e github: Simplifica a adoção de fuzzing para encontrar bugs de memória (buffer overflows, use-after-free) e crashes em linguagens compiladas. | Incompatível com Solidity/EVM |
| **ConFuzzius** | Categoria: DAST (Fuzzing Híbrido / Concólico) <br/> Relevância: Alta <br/> Open Source: Sim <br/> Comunidade: Não <br/> Licença: MIT | A combinação de técnicas é academicamente muito interessante e, em teoria, mais eficiente para encontrar bugs profundos do que o fuzzing puramente aleatório. | ConFuzzius foi o resultado de um projeto de pesquisa, não uma ferramenta construída para produção. Como tal, não é mantido, é difícil de configurar e não é robusto o suficiente para ser integrado em um pipeline de CI/CD. |
| **ContractFuzzer** | Categoria: DAST (Fuzzing) <br/> Relevância: Alta <br/> Open Source: Sim <br/> Comunidade: Não <br/> Licença: GPL-3.0 | Introduziu a ideia de testar dinamicamente os contratos com entradas semi-aleatórias como um método eficaz para encontrar bugs, uma abordagem que evoluiu significativamente desde então. | ContractFuzzer representa a primeira geração de fuzzing. As ferramentas modernas como Echidna e Foundry Fuzz usam property-based fuzzing, que é um paradigma muito mais poderoso. Em vez de apenas procurar por crashes, elas verificam se o contrato viola *regras de negócio* (invariantes) definidas pelo desenvolvedor, o que é infinitamente mais eficaz para encontrar bugs de lógica complexos. |
| **Echidna** | Categoria: DAST (Fuzzing / Property-Based Testing) <br/> Relevância: Altíssima <br/> Open Source: Sim <br/> Comunidade: Sim, muito ativa <br/> Licença: AGPL-3.0 | Ferramenta de fuzzing poderosa e agnóstica de framework. | Curva de aprendizado para escrever testes de propriedade. |
| **Foundry Fuzzing** | Categoria: DAST (Fuzzing) <br/> Relevância: Altíssima <br/> Open Source: Sim <br/> Comunidade: Sim, muito ativa <br/> Licença: Apache-2.0 / MIT | Perfeitamente integrado ao framework Foundry. | Embora poderoso, ele é mais focado em testes de fuzz "sem estado" ou com estado simples. |
| **Harvey** | Categoria: DAST (Fuzzing) <br/> Relevância: Alta <br/> Open Source: Sim <br/> Comunidade: Não <br/> Licença: GPL-3.0 | Em teoria, sua abordagem guiada pode ser mais eficiente para descobrir vulnerabilidades do que o fuzzing puramente aleatório, pois foca a energia em explorar novos caminhos de código em vez de testar repetidamente os mesmos caminhos óbvios. | Harvey é um protótipo de pesquisa, não uma ferramenta de produção mantida. O repositório está parado há anos. |
| **sFuzz** | Categoria: DAST (Fuzzing) <br/> Relevância: Alta <br/> Open Source: Sim <br/> Comunidade: Não <br/> Licença: GPL-3.0 | A pesquisa por trás do sFuzz focou em como tornar o fuzzing guiado mais rápido, o que é um desafio importante na área. | Assim como as outras ferramentas acadêmicas, sFuzz não é um produto mantido. É um artefato de pesquisa que demonstra um conceito, mas não é adequado para uso prático e contínuo em um ambiente de desenvolvimento. |

### Análise Simbólica

A análise simbólica explora sistematicamente os caminhos de execução do smart contract, utilizando símbolos matemáticos para representar entradas.

Nenhuma ferramenta de análise simbólica específica foi identificada na análise.
<!-- Manticore, Mythril, HoneyBadger, ConFuzzius, Conkas? -->

### Análise Detalhada das Ferramentas DAST

#### 1. Echidna

**Categoria**: DAST (Fuzzing / Property-Based Testing)
**Relevância Blockchain**: Altíssima
**Licenciamento**: AGPL-3.0

**Principais Vantagens:**
Ferramenta de fuzzing poderosa e agnóstica de framework.

**Principais Limitações:**
Curva de aprendizado para escrever testes de propriedade.

**Observações Adicionais:**
Echidna é um fuzzer de contrato inteligente avançado, projetado para realizar testes baseados em propriedades. Em vez de apenas enviar dados aleatórios, ele permite que o desenvolvedor defina invariantes (propriedades que devem ser sempre verdadeiras). A ferramenta então tenta, de forma inteligente, encontrar uma sequência de transações que quebre essas propriedades.

**Recomendação de Uso:**
Adequada para integração em pipelines open source. Suporte da comunidade disponível. Utilizar em ambiente de testes antes do deploy.

---

#### 2. Foundry Fuzzing

**Categoria**: DAST (Fuzzing)
**Relevância Blockchain**: Altíssima
**Licenciamento**: Apache-2.0 / MIT

**Principais Vantagens:**
Perfeitamente integrado ao framework Foundry.

**Principais Limitações:**
Embora poderoso, ele é mais focado em testes de fuzz "sem estado" ou com estado simples.

**Observações Adicionais:**
O fuzzing do Foundry não é uma ferramenta separada, mas uma funcionalidade profundamente integrada ao seu executor de testes, `forge test`.

**Recomendação de Uso:**
Adequada para integração em pipelines open source. Suporte da comunidade disponível. Utilizar em ambiente de testes antes do deploy.

---

#### 3. Harvey

**Categoria**: DAST (Fuzzing)
**Relevância Blockchain**: Alta
**Licenciamento**: GPL-3.0

**Principais Vantagens:**
Em teoria, sua abordagem guiada pode ser mais eficiente para descobrir vulnerabilidades do que o fuzzing puramente aleatório, pois foca a energia em explorar novos caminhos de código em vez de testar repetidamente os mesmos caminhos óbvios.

**Principais Limitações:**
Harvey é um protótipo de pesquisa, não uma ferramenta de produção mantida. O repositório está parado há anos.

**Recomendação de Uso:**
Adequada para integração em pipelines open source. Prioritária para implementação. Utilizar em ambiente de testes antes do deploy.

---

#### 4. CI Fuzz CLI

**Categoria**: DAST (Fuzzing)
**Relevância Blockchain**: Nenhuma
**Licenciamento**: Not specified

**Principais Vantagens:**
De acordo com informações levatadas no site e github: Simplifica a adoção de fuzzing para encontrar bugs de memória (buffer overflows, use-after-free) e crashes em linguagens compiladas.

**Principais Limitações:**
Incompatível com Solidity/EVM

**Observações Adicionais:**
Não foi possivel encontrar o repositorios deste projeto

**Recomendação de Uso:**
Utilizar em ambiente de testes antes do deploy.

---

#### 5. ConFuzzius

**Categoria**: DAST (Fuzzing Híbrido / Concólico)
**Relevância Blockchain**: Alta
**Licenciamento**: MIT

**Principais Vantagens:**
A combinação de técnicas é academicamente muito interessante e, em teoria, mais eficiente para encontrar bugs profundos do que o fuzzing puramente aleatório.

**Principais Limitações:**
ConFuzzius foi o resultado de um projeto de pesquisa, não uma ferramenta construída para produção. Como tal, não é mantido, é difícil de configurar e não é robusto o suficiente para ser integrado em um pipeline de CI/CD.

**Observações Adicionais:**
Protótipo de pesquisa influente que combinou fuzzing com execução simbólica.

**Recomendação de Uso:**
Adequada para integração em pipelines open source. Prioritária para implementação. Utilizar em ambiente de testes antes do deploy.

---

#### 6. sFuzz

**Categoria**: DAST (Fuzzing)
**Relevância Blockchain**: Alta
**Licenciamento**: GPL-3.0

**Principais Vantagens:**
A pesquisa por trás do sFuzz focou em como tornar o fuzzing guiado mais rápido, o que é um desafio importante na área.

**Principais Limitações:**
Assim como as outras ferramentas acadêmicas, sFuzz não é um produto mantido. É um artefato de pesquisa que demonstra um conceito, mas não é adequado para uso prático e contínuo em um ambiente de desenvolvimento.

**Observações Adicionais:**
Protótipo de pesquisa, inativo há vários anos.

**Recomendação de Uso:**
Adequada para integração em pipelines open source. Prioritária para implementação. Utilizar em ambiente de testes antes do deploy.

---

#### 7. ContractFuzzer

**Categoria**: DAST (Fuzzing)
**Relevância Blockchain**: Alta
**Licenciamento**: GPL-3.0

**Principais Vantagens:**
Introduziu a ideia de testar dinamicamente os contratos com entradas semi-aleatórias como um método eficaz para encontrar bugs, uma abordagem que evoluiu significativamente desde então.

**Principais Limitações:**
ContractFuzzer representa a primeira geração de fuzzing. As ferramentas modernas como Echidna e Foundry Fuzz usam property-based fuzzing, que é um paradigma muito mais poderoso. Em vez de apenas procurar por crashes, elas verificam se o contrato viola *regras de negócio* (invariantes) definidas pelo desenvolvedor, o que é infinitamente mais eficaz para encontrar bugs de lógica complexos.

**Observações Adicionais:**
ContractFuzzer foi uma das primeiras ferramentas a aplicar a técnica de fuzzing para testar a segurança de smart contracts.

**Recomendação de Uso:**
Adequada para integração em pipelines open source. Prioritária para implementação. Utilizar em ambiente de testes antes do deploy.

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
- Dependências em linguagens específicas (Solidity, Vyper)
- Verificação de contratos importados e herdados
- Análise de upgradability patterns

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
| **Solução Customizada** | Categoria: SCA <br/> Relevância: Altíssima <br/> Open Source: Não aplicável <br/> Comunidade: Não aplicável <br/> Licença: Custom (Livre para uso não-comercial) | Adaptado exatamente às nossas necessidades. | Requer desenvolvimento e manutenção de uma base de vulnerabilidades. |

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
| **Sonatype Nexus Lifecycle** | Para as empresas que a utilizam, oferece um controle extremamente granular sobre quais componentes de código aberto podem ser usados, com base em políticas de segurança, licença e qualidade. | Incompatível com Solidity/EVM |
| **Dependency-Track** | É uma excelente ferramenta para ter uma visão unificada e contínua do inventário de componentes de software de uma organização e seus riscos associados. | Dependency-Track **não gera** o SBOM, ele o consome. Para usá-lo, você primeiro precisaria de uma outra ferramenta SCA capaz de analisar seu projeto Solidity e gerar um SBOM preciso. |
| **OSS Index** | Uma das fontes de dados mais completas sobre vulnerabilidades em pacotes de software de código aberto, alimentando muitas outras ferramentas de SCA. | Nosso objetivo é encontrar uma ferramenta de *análise* para integrar em nosso pipeline. |
| **Mend Bolt** | Oferece uma maneira rápida de adicionar SCA a projetos no GitHub/Azure para as linguagens suportadas. | Assim como o Snyk e o Sonatype, é uma solução focada em ecossistemas de software tradicionais. |
| **Local PHP Security Checker** | Ótima para ecossistema (PHP). | Incompatível com Solidity/EVM |
| **LunaTrace by LunaSec** | Tenta ir além de simplesmente listar CVEs, oferecendo mais insights para ajudar na triagem. | Assim como Snyk, NPM Audit e Dependabot, sua análise se limita a linguagens de programação maiores e de uso geral. |
| **Horusec (realiza auditoria de dependências)** | Oferece um dashboard centralizado para visualizar os resultados de diferentes tipos de análise de segurança. | O módulo de SCA do Horusec enfrenta o mesmo problema de todas as outras ferramentas genéricas: ele foi construído para analisar manifestos de pacotes como `package.json` e `pom.xml`. Ele não possui um analisador ou uma base de dados de vulnerabilidades para as dependências de contratos Solidity. |


#### Motivos de Descarte

- **Baixa relevância para blockchain**: 12 ferramenta(s)
- **Licenciamento restritivo**: 4 ferramenta(s)


## Ferramentas Complementares

Além das ferramentas principais de SAST, DAST e SCA, foram identificadas ferramentas complementares que oferecem funcionalidades específicas ou suporte adicional ao processo de desenvolvimento seguro de smart contracts.

### Categorias de Ferramentas Complementares

- **Ferramentas de Auditoria**: Suporte ao processo de auditoria manual
- **Utilitários de Desenvolvimento**: IDEs, plugins e extensões
- **Ferramentas de Monitoramento**: Monitoramento em tempo real de contratos deployados
- **Frameworks de Teste**: Bibliotecas especializadas em testes de segurança

### Ferramentas Complementares Identificadas

| Ferramenta | Características | Vantagem Principal | Desvantagem Principal | Observações |
|----------|----------|----------|----------|----------|
| **Sec-helpers** | Categoria: Coleção de Scripts <br/> Relevância: Nenhuma <br/> Open Source: Sim <br/> Comunidade: Não <br/> Licença: Unlicense | Alguns scripts podem ser úteis para um pentester em uma tarefa específica. | Não foi projetado para ser uma ferramenta de análise automatizada para ser integrada em um pipeline de CI/CD | Parece ser uma coleção pessoal de scripts, não um projeto comunitário. |
| **Securify v2.0** | Categoria: SAST <br/> Relevância: Altíssima <br/> Open Source: Sim <br/> Comunidade: Não <br/> Licença: Apache-2.0 | Capaz de provar formalmente segurança de certas propriedades com regras em Datalog; possui boa precisão e baixo custo computacional. | Atualizações escassas; suporte limitado a versões novas do Solidity; pode gerar falsos positivos e requer contratos “flattened” (sem imports). | Ferramenta acadêmica sólida, ainda relevante em auditorias, mas não recebe updates constantes. Ideal para uso em pipelines de research ou validação de segurança de contratos legados. |
| **Semgrep** | Categoria: SAST <br/> Relevância: Média <br/> Open Source: Sim <br/> Comunidade: Sim, muito ativa <br/> Licença: LGPL-2.1 | Motor de regras extremamente rápido, customizável e moderno. | Menos detectores Solidity "out-of-the-box" que o Slither. | Sua principal força é a facilidade de escrever regras customizadas em um formato similar ao próprio código-fonte. Ele não faz uma análise profunda de fluxo de dados ou representação intermediária como o Slither, mas é excelente para encontrar "maus cheiros" (code smells), padrões de código inseguros e para reforçar guias de estilo de forma muito eficiente no pipeline de CI/CD. |
| **SonarQube** | Categoria: SAST <br/> Relevância: Baixa <br/> Open Source: Sim <br/> Comunidade: Sim, muito ativa <br/> Licença: LGPL-3.0 | Plataforma de qualidade de código completa com plugins de segurança. | Requer um plugin comunitário para Solidity; pode ser pesado de rodar. | A comunidade é ativa apenas para plataforma em geral e não para o ecossistema Solidity específico. Dependeriamos de plugins não Oficiais |
| **Horusec** | Categoria: SAST <br/> Relevância: Média <br/> Open Source: Sim <br/> Comunidade: Sim, muito ativa <br/> Licença: Apache-2.0 | Simplifica a execução de múltiplos scanners em um projeto com diversas linguagens, unificando a saída e a gestão dos resultados. | Camada de abstração desnecessária; É melhor integrar as ferramentas escolhidas diretamente em nosso CI/CD para ter controle total sobre suas versões, configurações e saídas. | Horusec é uma ferramenta de orquestração de segurança de código aberto que busca e identifica vulnerabilidades. Ele não possui seu próprio motor de análise, mas sim integra e executa uma variedade de outras ferramentas SAST (como Slither, Bandit, etc.) e centraliza os resultados em um único dashboard. |
| **Betterscan CE (Community Edition)** | Categoria: SAST <br/> Relevância: Média <br/> Open Source: Sim <br/> Comunidade: Sim, pouco ativa <br/> Licença: Apache-2.0 | Não possui análise própria, mas pode ser configurado para executar ferramentas que suportam Solidity; Permite rodar múltiplos scanners com um único comando, o que pode ser conveniente para projetos poliglota. | Usar um orquestrador neste estágio nos distanciaria do controle fino da configuração, da análise detalhada da saída e da compreensão das nuances de cada ferramenta individual. | Betterscan CE é uma ferramenta que age como um "wrapper" ou orquestrador. Ela simplifica a execução de um conjunto de outras ferramentas de análise de código (como Semgrep, Gitleaks, Trivy) e ajuda a agregar os resultados. |
| **HuskyCI** | Categoria: SAST <br/> Relevância: Média <br/> Open Source: Sim <br/> Comunidade: Sim, pouco ativa <br/> Licença: Apache-2.0 | Permite que uma equipe de segurança gerencie a análise de múltiplos repositórios e linguagens a partir de um único ponto. | Similar ao Horusec e Betterscan, nosso objetivo é qualificar as ferramentas-fonte. | HuskyCI é uma plataforma open-source que orquestra a execução de vários linters e ferramentas de segurança em projetos. Poder ser em conjunto com o gitleaks para encontrar chaves expostas. |
| **Solhint** | Categoria: SAST - Linter <br/> Relevância: Altíssima <br/> Open Source: Sim <br/> Comunidade: Sim, muito ativa <br/> Licença: MIT | Uma ferramenta indispensável para manter a qualidade e a higiene do código. | Seu propósito é diferente. Ele não foi projetado para verificar se a versão do `@openzeppelin/contracts` que você está usando tem uma vulnerabilidade conhecida. | Solhint é um linter de análise estática para Solidity. |
| **Framework de Detecção baseado em GPT/LLM** | Categoria: SAST (Análise via IA) <br/> Relevância: Altíssima <br/> Open Source: Não Aplicável <br/> Comunidade: Sim, muito ativa <br/> Licença: Não Aplicável | Diferente de scanners baseados em regras, um LLM pode, teoricamente, "entender" a intenção do código e encontrar falhas de lógica de negócio. Além disso, ele pode explicar a vulnerabilidade e sugerir correções de forma muito mais clara e contextualizada. | Esta tecnologia ainda está em sua infância para este caso de uso. Os LLMs podem "alucinar" e reportar falsos positivos com alta confiança, ou deixar passar vulnerabilidades óbvias (falsos negativos). A natureza não-determinística dos modelos torna difícil garantir resultados consistentes, o que é um problema para a integração em um pipeline de CI/CD que exige confiança e repetibilidade. | Esta categoria não se refere a uma única ferramenta, mas à abordagem emergente de usar Modelos de Linguagem Grandes (LLMs), como a tecnologia por trás do GPT-4, para analisar código Solidity em busca de vulnerabilidades. |
| **NPM Audit** | Categoria: SCA <br/> Relevância: Baixa <br/> Open Source: Sim <br/> Comunidade: Sim, muito ativa <br/> Licença: Artistic-2.0 | Por ser nativo do NPM, não requer instalação adicional e é trivial de executar. É uma primeira linha de defesa essencial para qualquer projeto baseado em Node.js. | Este é o ponto crucial. `npm audit` pode dizer se a sua versão do `hardhat` ou `ethers` tem uma vulnerabilidade JavaScript, o que é útil para a segurança do seu *ambiente de desenvolvimento*. No entanto, ele não tem conhecimento sobre o *código Solidity* dentro de pacotes como `@openzeppelin/contracts`. | Ferramenta integrado ao NPM |
| **Trivy** | Categoria: SCA <br/> Relevância: Nenhuma <br/> Open Source: Sim <br/> Comunidade: Sim, muito ativa <br/> Licença: Apache-2.0 | É extremamente fácil de instalar e usar, oferece resultados muito rápidos e suporta uma vasta gama de gerenciadores de pacotes e sistemas operacionais, tornando-se um padrão para a segurança de Cloud Native. | O universo do Trivy é o de pacotes de software tradicionais e suas respectivas bases de vulnerabilidades (NVD, CVEs). | Nenhuma |

### Análise das Ferramentas Complementares

#### SAST

**Securify v2.0**
- **Função**: Capaz de provar formalmente segurança de certas propriedades com regras em Datalog; possui boa precisão e baixo custo computacional.
- **Aplicação**: Ferramenta acadêmica sólida, ainda relevante em auditorias, mas não recebe updates constantes. Ideal para uso em pipelines de research ou validação de segurança de contratos legados.
- **Licença**: Apache-2.0

**Semgrep**
- **Função**: Motor de regras extremamente rápido, customizável e moderno.
- **Aplicação**: Sua principal força é a facilidade de escrever regras customizadas em um formato similar ao próprio código-fonte. Ele não faz uma análise profunda de fluxo de dados ou representação intermediária como o Slither, mas é excelente para encontrar "maus cheiros" (code smells), padrões de código inseguros e para reforçar guias de estilo de forma muito eficiente no pipeline de CI/CD.
- **Licença**: LGPL-2.1

**SonarQube**
- **Função**: Plataforma de qualidade de código completa com plugins de segurança.
- **Aplicação**: A comunidade é ativa apenas para plataforma em geral e não para o ecossistema Solidity específico. Dependeriamos de plugins não Oficiais
- **Licença**: LGPL-3.0

**Horusec**
- **Função**: Simplifica a execução de múltiplos scanners em um projeto com diversas linguagens, unificando a saída e a gestão dos resultados.
- **Aplicação**: Horusec é uma ferramenta de orquestração de segurança de código aberto que busca e identifica vulnerabilidades. Ele não possui seu próprio motor de análise, mas sim integra e executa uma variedade de outras ferramentas SAST (como Slither, Bandit, etc.) e centraliza os resultados em um único dashboard.
- **Licença**: Apache-2.0

**Betterscan CE (Community Edition)**
- **Função**: Não possui análise própria, mas pode ser configurado para executar ferramentas que suportam Solidity; Permite rodar múltiplos scanners com um único comando, o que pode ser conveniente para projetos poliglota.
- **Aplicação**: Betterscan CE é uma ferramenta que age como um "wrapper" ou orquestrador. Ela simplifica a execução de um conjunto de outras ferramentas de análise de código (como Semgrep, Gitleaks, Trivy) e ajuda a agregar os resultados.
- **Licença**: Apache-2.0

**HuskyCI**
- **Função**: Permite que uma equipe de segurança gerencie a análise de múltiplos repositórios e linguagens a partir de um único ponto.
- **Aplicação**: HuskyCI é uma plataforma open-source que orquestra a execução de vários linters e ferramentas de segurança em projetos. Poder ser em conjunto com o gitleaks para encontrar chaves expostas.
- **Licença**: Apache-2.0

#### SAST - Linter

**Solhint**
- **Função**: Uma ferramenta indispensável para manter a qualidade e a higiene do código.
- **Aplicação**: Solhint é um linter de análise estática para Solidity.
- **Licença**: MIT

#### SAST (Análise via IA)

**Framework de Detecção baseado em GPT/LLM**
- **Função**: Diferente de scanners baseados em regras, um LLM pode, teoricamente, "entender" a intenção do código e encontrar falhas de lógica de negócio. Além disso, ele pode explicar a vulnerabilidade e sugerir correções de forma muito mais clara e contextualizada.
- **Aplicação**: Esta categoria não se refere a uma única ferramenta, mas à abordagem emergente de usar Modelos de Linguagem Grandes (LLMs), como a tecnologia por trás do GPT-4, para analisar código Solidity em busca de vulnerabilidades.
- **Licença**: Não Aplicável

#### Coleção de Scripts

**Sec-helpers**
- **Função**: Alguns scripts podem ser úteis para um pentester em uma tarefa específica.
- **Aplicação**: Parece ser uma coleção pessoal de scripts, não um projeto comunitário.
- **Licença**: Unlicense

#### SCA

**NPM Audit**
- **Função**: Por ser nativo do NPM, não requer instalação adicional e é trivial de executar. É uma primeira linha de defesa essencial para qualquer projeto baseado em Node.js.
- **Aplicação**: Ferramenta integrado ao NPM
- **Licença**: Artistic-2.0

**Trivy**
- **Função**: É extremamente fácil de instalar e usar, oferece resultados muito rápidos e suporta uma vasta gama de gerenciadores de pacotes e sistemas operacionais, tornando-se um padrão para a segurança de Cloud Native.
- **Aplicação**: Ferramenta especializada
- **Licença**: Apache-2.0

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
| **Manticore** | Categoria: DAST (Análise Simbólica / Concólica) <br/> Relevância: Altíssima <br/> Open Source: Sim <br/> Comunidade: Sim, muito ativa <br/> Licença: AGPL-3.0 | Por ser uma API Python, permite a criação de scripts de análise altamente personalizados. | Manticore não é uma ferramenta para iniciantes. |
| **Echidna** | Categoria: DAST (Fuzzing / Property-Based Testing) <br/> Relevância: Altíssima <br/> Open Source: Sim <br/> Comunidade: Sim, muito ativa <br/> Licença: AGPL-3.0 | Ferramenta de fuzzing poderosa e agnóstica de framework. | Curva de aprendizado para escrever testes de propriedade. |
| **Slither** | Categoria: SAST <br/> Relevância: Altíssima <br/> Open Source: Sim <br/> Comunidade: Sim, muito ativa <br/> Licença: AGPL-3.0 | Padrão da indústria, maior cobertura de vulnerabilidades Solidity. | Pode ser lento em projetos muito grandes; requer Python. |
| **Mythril** | Categoria: SAST / DAST <br/> Relevância: Altíssima <br/> Open Source: Sim <br/> Comunidade: Sim, pouco ativa <br/> Licença: Apache-2.0 | Excelente em análise simbólica para encontrar casos de borda. | Menos focado em SAST puro; comunidade menos ativa que Slither. |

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
Atende aos critérios de pré-seleção estabelecidos. Solução open source com flexibilidade de customização. Comunidade ativa garantindo suporte e atualizações.

**Papel na Toolchain:**
Análise estática de código durante o desenvolvimento, integrada ao pipeline de CI/CD para detecção precoce de vulnerabilidades.

**Integração Recomendada:**
Integrar como pre-commit hook e step obrigatório no pipeline de CI/CD. Configurar para bloquear merges com vulnerabilidades críticas.

**Configuração Inicial:**
Configuração inicial recomendada baseada nas melhores práticas para Mythril. Ajustar regras conforme padrões de codificação da equipe.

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

##### 4. Manticore (DAST (Análise Simbólica / Concólica))

**Justificativa da Seleção:**
Atende aos critérios de pré-seleção estabelecidos. Solução open source com flexibilidade de customização. Comunidade ativa garantindo suporte e atualizações.

**Papel na Toolchain:**
Análise dinâmica em ambiente de teste, simulando ataques e condições adversas antes do deploy em produção.

**Integração Recomendada:**
Executar em ambiente de staging antes de cada deploy. Integrar com testes automatizados para validação contínua.

**Configuração Inicial:**
Configuração inicial recomendada baseada nas melhores práticas para Manticore. Ajustar regras conforme padrões de codificação da equipe.

---

#### Análise de Cobertura

A toolchain selecionada oferece:

 **Análise Estática (SAST)**: Cobertura durante desenvolvimento
 **Análise Dinâmica (DAST)**: Cobertura em tempo de execução
 **Análise de Composição (SCA)**: Solução customizada necessária

### Ferramentas Complementares

As seguintes ferramentas foram identificadas como complementares à toolchain principal, oferecendo funcionalidades especializadas:

### Ferramentas Complementares Recomendadas

| Ferramenta | Características | Vantagem Principal | Desvantagem Principal | Observações |
|----------|----------|----------|----------|----------|
| **Horusec** | Categoria: SAST <br/> Relevância: Média <br/> Open Source: Sim <br/> Comunidade: Sim, muito ativa <br/> Licença: Apache-2.0 | Simplifica a execução de múltiplos scanners em um projeto com diversas linguagens, unificando a saída e a gestão dos resultados. | Camada de Abstração Desnecessária;É melhor integrar as ferramentas escolhidas diretamente em nosso CI/CD para ter controle total sobre suas versões, configurações e saídas. | Horusec é uma ferramenta de orquestração de segurança de código aberto que busca e identifica vulnerabilidades. Ele não possui seu próprio motor de análise, mas sim integra e executa uma variedade de outras ferramentas SAST (como Slither, Bandit, etc.) e centraliza os resultados em um único dashboard. |
| **Securify v2.0** | Categoria: SAST <br/> Relevância: Altíssima <br/> Open Source: Sim <br/> Comunidade: Não <br/> Licença: Apache-2.0 | Capaz de provar formalmente segurança de certas propriedades com regras em Datalog; possui boa precisão e baixo custo computacional. | Atualizações escassas; suporte limitado a versões novas do Solidity; pode gerar falsos positivos e requer contratos “flattened” (sem imports). | Ferramenta acadêmica sólida, ainda relevante em auditorias, mas não recebe updates constantes. Ideal para uso em pipelines de research ou validação de segurança de contratos legados. |

#### Estratégia de Implementação Complementar

**Horusec**
- **Função Específica**: Simplifica a execução de múltiplos scanners em um projeto com diversas linguagens, unificando a saída e a gestão dos resultados.
- **Cenário de Uso**: Horusec é uma ferramenta de orquestração de segurança de código aberto que busca e identifica vulnerabilidades. Ele não possui seu próprio motor de análise, mas sim integra e executa uma variedade de outras ferramentas SAST (como Slither, Bandit, etc.) e centraliza os resultados em um único dashboard.
- **Prioridade**: Média

**Securify v2.0**
- **Função Específica**: Capaz de provar formalmente segurança de certas propriedades com regras em Datalog; possui boa precisão e baixo custo computacional.
- **Cenário de Uso**: Ferramenta acadêmica sólida, ainda relevante em auditorias, mas não recebe updates constantes. Ideal para uso em pipelines de research ou validação de segurança de contratos legados.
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
