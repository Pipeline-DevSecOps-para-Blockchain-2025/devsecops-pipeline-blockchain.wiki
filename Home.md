# Pipeline DevSecOps para Smart Contracts
Welcome to the devsecops-pipeline-blockchain wiki!

<p align="center">
  <img src="https://raw.githubusercontent.com/Pipeline-DevSecOps-para-Blockchain-2025/devsecops-pipeline-blockchain/main/images/image2.png" alt="DevSecOps" width="80%">
</p>

## Visão Geral
Este projeto tem como objetivo a construção de uma **pipeline DevSecOps voltada para aplicações blockchain**, com foco específico em **contratos inteligentes escritos em Solidity**.

A pipeline integra ferramentas de **análise estática, execução simbólica e fuzzing**, organizadas em estágios formais de CI/CD, de forma a permitir:
- execução reprodutível das análises,
- comparação objetiva entre ferramentas,
- e bloqueio automático de entregas com base em critérios de severidade.

A Wiki centraliza o conhecimento técnico e as decisões arquiteturais do projeto, servindo como **fonte única da verdade** para documentação, resultados e onboarding de novos colaboradores.

## Objetivos do Projeto
1. Projetar e documentar uma **pipeline DevSecOps reproduzível** para contratos Solidity;
2. Avaliar e comparar ferramentas de segurança amplamente utilizadas no ecossistema Ethereum;
3. Garantir **previsibilidade de ambiente** por meio de Docker e execução local controlada;
4. Consolidar resultados técnicos (benchmarks, métricas e achados) de forma estruturada e rastreável;
5. Facilitar a evolução futura da pipeline e a entrada de novos contribuidores.

## Stack Tecnológica (Visão Resumida)
As principais decisões técnicas do projeto incluem:

- **Blockchain-alvo:** Ethereum Sepolia (testnet pública), com execução local via Anvil para CI;
- **Framework de desenvolvimento:** Foundry como base (testes e fuzzing), com Hardhat como apoio quando necessário;
- **Compilador e EVM:** Solidity `0.8.30`, com `evmVersion = "cancun"` para maior compatibilidade com ferramentas;
- **CI/CD:** Jenkins orquestrando estágios em Docker, com gates formais por severidade.

As justificativas detalhadas dessas escolhas estão documentadas nas seções específicas da Wiki.

## Navegação
- **Fluxo do pipeline**
  - [Fluxograma CI/CD Implementado](./Fluxograma-CI-CD-Implementado)

- **Relatórios pré-projeto**
  - [Relatório de Pesquisa - Qualificação de Ferramentas de Segurança para Smart Contracts](./Relatório-de-Pesquisa-‐-Qualificação-de-Ferramentas-de-Segurança-para-Smart-Contracts-(Pré‐seleção))
  - [Relatório Comparativo - Imagens Docker para Toolchain de Segurança](./Relatório-Comparativo-‐-Imagens-Docker)

- **Arquitetura**
  - [Documento de Arquitetura DevSecOps](./Documento-de-Arquitetura-DevSecOps)
  - [Arquitetura e Fluxo](Arquitetura-e-Fluxo)
  - [Documentação do Jenkins Server Config](./Documentação-do-Jenkins-Server-Config)

- **Ferramentas de Análise**
  - [Seleção das Ferramentas SAST](./Seleção-das-Ferramentas-SAST)
  - [Seleção das Ferramentas DAST](./Seleção-das-Ferramentas-DAST)
  - [Seleção das Ferramentas SCA](./Seleção-das-Ferramentas-SCA)
  - [Análise da Ferramenta SmartBugs](./Análise-da-Ferramenta-SmartBugs)
  - [Ferramentas em Avaliação: Aderyn, Medusa e Halmos](./Análise-das-Ferramentas-em-Avaliação---Aderyn,-Medusa-e-Halmos)
  - [Ferramentas Complementares SAST, DAST e SCA](./Documentação-das-Ferramentas-Complementares---SAST,-DAST-e-SCA)
  - [Slither (SAST)](Avaliação-de-Ferramenta-‐-Slither)
  - [Mythril (SAST/DAST)](Avaliação-de-Ferramenta-‐-Mythril)
  - [Echidna (Fuzz)](Avaliação-de-Ferramenta-‐-Echidna)
  - [Manticore (Symbolic)](Avaliação-de-Ferramenta-‐-Manticore)
  - [Foundry (Fuzz)](Avaliação-de-Ferramenta-‐-Foundry)

- **Gerenciamento do projeto**
  - [Stack de Tecnologia do Projeto](./Stack-de-Tecnologia-do-Projeto)
  - [Matriz de Responsabilidade](./Matriz-de-Responsabilidade-(RACI))

- **Análise de Risco**
  - [EVM Object Format](./Possíveis-Impactos-da-Transição-para-EOF)

- **Resultados**
  - [Benchmarks & Comparativos Docker](Benchmarks-e-Comparativos)

- **Contribuição**
  - [Guia de Contribuição](Guia-de-Contribuicao)
