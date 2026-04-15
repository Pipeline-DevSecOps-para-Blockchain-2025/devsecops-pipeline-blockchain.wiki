# Análise das Ferramentas em Avaliação - Aderyn, Medusa e Halmos

## 1. Contexto da Inclusão

Durante a revisão da toolchain de segurança para smart contracts, foram identificadas três ferramentas modernas com potencial de complementar a arquitetura atual: **Aderyn**, **Medusa** e **Halmos**. Essas ferramentas não substituem, neste momento, os componentes principais já definidos para a pipeline, mas devem permanecer registradas como **possibilidades em avaliação**.

A inclusão nesta documentação tem caráter exploratório. O objetivo é registrar o motivo da entrada dessas ferramentas no radar técnico, os sinais de maturidade observados, os pontos fortes, os riscos e a ação recomendada antes de qualquer adoção oficial.

## 2. Posicionamento na Arquitetura

| Ferramenta | Papel esperado | Status no projeto |
| :--- | :--- | :--- |
| **Aderyn** | Possível complemento SAST para análise estática Solidity, relatórios e uso em IDE/CI. | Em avaliação, sem adoção como gate. |
| **Medusa** | Possível complemento DAST para fuzzing EVM em campanhas mais longas ou comparativas. | Em avaliação, sem adoção como gate. |
| **Halmos** | Possível complemento de verificação simbólica usando testes Foundry/Solidity como especificações. | Em avaliação, não classificado como DAST principal. |

## 3. Tabela de Avaliação para Cadastro

| Ferramenta | Categoria Principal | Relevância para Blockchain (Solidity) | Open Source | Licença | Comunidade Ativa | Comentários | Pró Principal (Ponto Forte) | Contra Principal (Ponto Fraco) | Veredito (Ação) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Aderyn** | SAST / Análise Estática de Smart Contracts | **Alta.** Ferramenta específica para Solidity, baseada em Rust, focada em detectar vulnerabilidades em smart contracts por análise estática. | Sim | GPL-3.0 | Sim, ativa | Mantida pela Cyfrin, com documentação oficial, extensão VS Code, GitHub Action/CI Assistant, suporte a Foundry/Hardhat e geração de relatórios em Markdown, JSON e SARIF [[1]](#ref-1). | Integração simples com projetos Foundry/Hardhat e boa experiência para desenvolvimento local e CI. | Precisa ser comparada com Slither em cobertura, falsos positivos, maturidade dos detectores e aderência aos padrões do projeto. | **Manter como possibilidade para avaliação SAST.** Não substituir Slither neste momento; executar PoC comparando achados, tempo de execução e qualidade dos relatórios. |
| **Medusa** | DAST / Fuzzing de Smart Contracts | **Alta.** Fuzzer EVM inspirado no Echidna, com execução paralela, fuzzing guiado por cobertura e integração com go-ethereum [[3]](#ref-3). | Sim | AGPL-3.0 | Sim, ativa | Mantida no ecossistema Crytic/Trail of Bits. A Trail of Bits descreve o Medusa como um fuzzer EVM moderno com foco em escala, execução paralela, geração inteligente de valores e fuzzing on-chain [[4]](#ref-4). | Fuzzing paralelo e guiado por cobertura, com potencial de campanhas mais eficientes e escaláveis. | Maturidade operacional no projeto ainda precisa ser comprovada; pode exigir criação ou adaptação de invariantes e configuração própria. | **Manter como possibilidade forte para avaliação DAST.** Não colocar como gate obrigatório; executar PoC comparando tempo, cobertura e achados contra Foundry/Echidna. |
| **Halmos** | Verificação Simbólica / Formal Verification complementar | **Alta, mas complementar.** Focado em smart contracts EVM e integração com testes Solidity/Foundry, permitindo reutilizar testes como especificações simbólicas [[5]](#ref-5). | Sim | AGPL-3.0 | Moderada/ativa | Projeto da a16z voltado a symbolic testing. Não é DAST clássico: atua melhor como camada complementar para propriedades críticas, verificação simbólica e casos que exigem mais confiança formal [[6]](#ref-6). | Reaproveita testes Foundry/Solidity para execução simbólica, reduzindo o esforço de criar especificações formais separadas. | Execução simbólica pode ser cara e limitada por bounded symbolic execution; pode exigir ajuste de bounds, solvers e triagem especializada. | **Manter como possibilidade complementar.** Não classificar como DAST principal; avaliar em PoC para funções críticas, invariantes sensíveis e propriedades de segurança específicas. |

## 4. Critérios de Avaliação em PoC

Antes de qualquer inclusão na pipeline oficial, recomenda-se executar uma PoC controlada com os seguintes critérios:

1. **Cobertura real:** comparar vulnerabilidades encontradas contra Slither, Foundry Fuzzing e Echidna.
2. **Tempo de execução:** medir duração em contratos pequenos, médios e complexos.
3. **Falsos positivos:** registrar ruído operacional e esforço de triagem.
4. **Integração com CI:** avaliar facilidade de execução em Jenkins, Docker e ambientes Windows/WSL quando aplicável.
5. **Formato de relatório:** verificar compatibilidade com Markdown, JSON, SARIF ou outros formatos úteis para auditoria.
6. **Manutenção:** observar releases, issues, documentação e atividade da comunidade.

## 5. Decisão Atual

A decisão atual é **não promover nenhuma das três ferramentas para a toolchain principal obrigatória**. Elas entram como ferramentas em avaliação, com papéis diferentes:

- **Aderyn:** candidato complementar de SAST.
- **Medusa:** candidato complementar de DAST/fuzzing.
- **Halmos:** candidato complementar de verificação simbólica/formal.

Essa decisão evita aumentar a complexidade da pipeline antes de validar valor prático. A prioridade continua sendo manter uma toolchain principal enxuta, com **Slither**, **Foundry Fuzzing**, **Echidna** e a estratégia de **SCA/SBOM** já definida, usando ferramentas adicionais apenas quando agregarem cobertura mensurável.

## 6. Bibliografia de Referência

* <a id="ref-1"></a>**Cyfrin.** *Aderyn - Solidity Static Analyzer*. Disponível em: <https://github.com/Cyfrin/aderyn>
* <a id="ref-2"></a>**Cyfrin Docs.** *Aderyn Documentation*. Disponível em: <https://aderyn.cyfrin.io/overview>
* <a id="ref-3"></a>**Crytic.** *Medusa - Smart Contract Fuzzer*. Disponível em: <https://github.com/crytic/medusa>
* <a id="ref-4"></a>**Trail of Bits.** *Unleashing Medusa: Fast and scalable smart contract fuzzing*. Disponível em: <https://blog.trailofbits.com/2025/02/14/unleashing-medusa-fast-and-scalable-smart-contract-fuzzing/>
* <a id="ref-5"></a>**a16z.** *Halmos - Symbolic Testing for EVM Smart Contracts*. Disponível em: <https://github.com/a16z/halmos>
* <a id="ref-6"></a>**a16z crypto.** *Symbolic testing with Halmos: Leveraging existing tests for formal verification*. Disponível em: <https://a16zcrypto.com/posts/article/symbolic-testing-with-halmos-leveraging-existing-tests-for-formal-verification/>
