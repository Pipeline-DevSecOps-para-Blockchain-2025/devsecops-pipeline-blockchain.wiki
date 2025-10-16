<!-- # Possíveis Impactos da Transição para EOF -->

## Definição do EVM Object Format (EOF)

O EVM Object Format (EOF) é um conjunto de propostas (EIPs) que definem um novo formato de bytecode para os Smarts Contracts da Ethereum radicalmente diferente do formato atual. O novo formato abandona a simplicidade original da EVM [[1]][eof-upgrade-explained], em que o contratos eram apenas uma sequência de opcodes, e trás estruturas rígidas e restritas para o que pode ser distribuído na Blockchain. Em especial, o EOF trás versionamento explícito do bytecode ([EIP-3540][EIP-3540]), separação entre instruções e dados ([EIP-7480][EIP-7480]), divisão entre seções de código ([EIP-4750][EIP-4750]), saltos estáticos ([EIP-4200][EIP-4200], [EIP-6206][EIP-6206]), e instruções especializadas ([EIP-7620][EIP-7620], [EIP-7069][EIP-7069], [EIP-5920][EIP-5920]), que permitem um entendimento melhor do [fluxo de controle][cfg] do bytecode antes mesmo que ele seja executado.

A vantagem do EOF não é só de permitir melhores análises estáticas, mas em exigir algumas elas. No caso, código em EOF é verificado em tempo de *deploy* ([EIP-3670][EIP-3670], [EIP-5450][EIP-5450]), o que garante que algumas classes de bugs sejam completamente evitadas (como [stack overflows e underflows][EIP-5450]) e evita verificações redundantes em cada execução do *runtime*. Por conta disso, EOF é considerado mais seguro e mais eficiente que o bytecode tradicional, apesar de ser ter um deploy mais complexo e set menos flexível em runtime. Todo contrato EOF inicia com o byte 0xEF, reservado desde da EVM London de 2021 ([EIP-3541][EIP-3541]), e apenas esses contratos são validados com as restrições do EOF. Os demais contratos continuam funcionando como antes.

Todas as propostas relacionadas ao EOF podem ser vistas no [meta EIP-7692][EIP-7692].

[eof-upgrade-explained]: https://ethereumclassic.org/blog/2023-01-17-the-evm-object-format-eof-upgrade-explained "The EVM Object Format (EOF) Upgrade Explained"
[EIP-3540]: https://eips.ethereum.org/EIPS/eip-3540 "EIP-3540: EOF - EVM Object Format v1"
[EIP-7480]: https://eips.ethereum.org/EIPS/eip-7480 "EIP-7480: EOF - Data section access instructions"
[EIP-4750]: https://eips.ethereum.org/EIPS/eip-4750 "EIP-4750: EOF - Functions"
[EIP-7834]: https://eips.ethereum.org/EIPS/eip-7834 "EIP-7834: Separate Metadata Section for EOF"
[EIP-4200]: https://eips.ethereum.org/EIPS/eip-4200 "EIP-4200: EOF - Static relative jumps"
[EIP-6206]: https://eips.ethereum.org/EIPS/eip-6206 "EIP-6206: EOF - JUMPF and non-returning functions"
[EIP-7620]: https://eips.ethereum.org/EIPS/eip-7620 "EIP-7620: EOF Contract Creation"
[EIP-7069]: https://eips.ethereum.org/EIPS/eip-7069 "EIP-7069: Revamped CALL instructions"
[EIP-5920]: https://eips.ethereum.org/EIPS/eip-5920 "EIP-5920: PAY opcode"
[cfg]: https://en.wikipedia.org/wiki/Control-flow_graph "Control-flow graph"
[EIP-3670]: https://eips.ethereum.org/EIPS/eip-3670 "EIP-3670: EOF - Code Validation"
[EIP-5450]: https://eips.ethereum.org/EIPS/eip-5450 "EIP-5450: EOF - Stack Validation"
[EIP-3541]: https://eips.ethereum.org/EIPS/eip-3541 "EIP-3541: Reject new contract code starting with the 0xEF byte"
[EIP-7692]: https://eips.ethereum.org/EIPS/eip-7692 "EIP-7692: EVM Object Format (EOFv1) Meta"

## Data de Lançamento

O EOF foi idealizado quando a Ethereum ainda seguia o modelo *proof-of-work* ([EIP-3540 de 2021][EIP-3540]) e era planejado entrar em atividade a partir de 2023 ou 2024 [[1]][eof-upgrade-explained] [[2]][cancun-upgrade], mas foi sendo adiado por conta do [*merge*][the-merge] e a introdução do [*protodanksharding*][understanding-decun]. A implementação do EOF nas testnets foi replanejada para o [começo de 2025][ethereum-object-format], sendo depois removido da Pectra e Fusaka ([Ethereum Removes EVM Object Format from Fusaka Upgrade][ethereum-removes-eof]). A próxima oportunidade será a partir de março de 2026, porém as propostas parecem ter estagnado com o tempo.

Aqui um exemplo de contrato EOF simples que foi negado na testnet Holesky (Fusaka desde 01/10/2025) por "opcode 0xef not defined": [0x04e7fe37f75d69a4273de7c9ee63f46952f553cbebf62045b5a86fee15bdcf59](https://holesky.etherscan.io/tx/0x04e7fe37f75d69a4273de7c9ee63f46952f553cbebf62045b5a86fee15bdcf59)

[cancun-upgrade]: https://ethereum-magicians.org/t/cancun-network-upgrade-meta-thread/12060 "Cancun Network Upgrade Meta Thread"
[the-merge]: https://ethereum.org/roadmap/merge/ "The Merge"
[understanding-decun]: https://a16zcrypto.com/posts/article/understanding-dencun-upgrade-protodanksharding-surge-merge/ "Understanding Dencun, the biggest upgrade to Ethereum since The Merge"
[ethereum-object-format]: https://blog.blockmagnates.com/ethereum-object-format-what-s-new-a933c9d20afd "Ethereum Object Format. What´s new?"
[ethereum-removes-eof]: https://thedefiant.io/news/blockchains/ethereum-removes-evm-object-format-fusaka-upgrade-eyes-glamsterdam-b97edac0 "Ethereum Removes EVM Object Format from Fusaka Upgrade, Eyes Glamsterdam"

## Impacto nas Ferramentas

### SAST - Baixo/Alto

Ferramentas SAST baseadas em análise de código-fonte Solidity devem ter um impacto relativamente baixo com a mudança para EOF, uma que a linguagem Solidity não tem mudanças diretas do novo formato. Nenhuma das ferramentas de análise de Solidity consideradas ([Slither][slither], [Securify2][securify2], [Semgrep][semgrep], [Solhint][solhint]) tem suporte aos 19 opcodes adicionados [[3]][against-eof] e considera os 16 opcodes removidos de EOF. No entanto, muitas dessas ferramentas já não analisam blocos de `assembly` puros muito profundamente, portanto o impacto esperado é baixo.

Por outro lado, as ferramentas de análise de bytecode EVM ([Mythril][mythril], [MAIAN][maian]) vão precisar de mais mudanças para dar suporte ao novo formato. Essas mudanças ainda não estão implementadas e talvez não sejam nem sequer cogitadas em projetos não muito ativos, como o MAIAN que está 3 anos sem novos commits.

[slither]: https://github.com/crytic/slither "Slither, the smart contract static analyzer"
[securify2]: https://github.com/eth-sri/securify2 "Securify v2.0"
[semgrep]: https://github.com/Decurity/semgrep-smart-contracts "Semgrep rules for smart contracts"
[solhint]: https://github.com/protofire/solhint "Solhint is an open-source project to provide a linting utility for Solidity code."
[against-eof]: https://mariusvanderwijden.github.io/blog/2024/07/12/EOF/ "Why I am against EOF in Pectra"
[mythril]: https://github.com/ConsenSysDiligence/mythril "Mythril is a symbolic-execution-based securty analysis tool for EVM bytecode."
[maian]: https://github.com/smartbugs/MAIAN "MAIAN: automatic tool for finding trace vulnerabilities in Ethereum smart contracts"

### DAST - Baixo

As ferramentas DAST em geral não são afetadas, já que os métodos de interação com os contratos EOF são através das mesmas APIs RPC. No entanto, o executor de algumas ferramentas precisa de ser atualizado com suporte ao formato EOF.

- [Echidna][echidna]: contratos (re)compilados antes da execução, risco baixo.
- [Foundry Fuzzing][foundry]: contratos (re)compilados antes da execução, risco baixo.
- [Mythril (Simbólica)][mythril]: sem suporte para EOF, mas com comunidade ativa, risco médio.
- [Manticore][manticore]: sem suporte para EOF, sem implementação de features novas, risco alto.

[echidna]: https://github.com/crytic/echidna "Echidna: A Fast Smart Contract Fuzzer"
[foundry]: https://github.com/foundry-rs/foundry "Foundry is a blazing fast, portable and modular toolkit for Ethereum application development written in Rust."
[manticore]: https://github.com/trailofbits/manticore "Symbolic execution tool"

### SCA - Nenhum

As ferramenta de SCA em geral analizam somente metadados, arquivos de configuração ou listas de `import`s de código-fonte Solidity, que não vão sofrer alterações. Não é esperado nenhum tipo de impacto nesse caso.

---

## Impacto Geral - Baixo

A maioria das ferramentas de análise de segurança sofrerão pouco ou nenhum impacto com a mudança da Ethereum para EOF. Mesmo para as que serão afetadas diretamente, como no caso do Mythril, ainda não há nenhum indicativo que o formato deve ser aceito em um futuro próximo, portanto ainda têm tempo para as adaptações necessárias. Mesmo após o suporte para EOF ser habilitado, o formato antigo ainda vai continuar sendo válido e as ferramentas antigas devem continuar funcionando.

Dentre todas as ferramentas observadas, apenas `solc` e `hardhat` têm suporte experimental para EOF, mas elas não são usadas para análise de segurança. Forge também teve uma suporte inicial para EOF, mas [acabou sendo removido na versão 1.3.0][eof-support-removed].

[eof-support-removed]: https://github.com/foundry-rs/foundry/issues/10945#issuecomment-3045062479 "upcoming v1.3.0, EOF support removed"

<!-- MELHORIAS FUTURAS: -->
<!-- Concordo com a conclusão que a EOF não sera implementado em um futuro proximo, mas no texto poderia ter sido mais explicito como no artigo "Why I am against EOF in Pectra" -->
<!-- Também lavantar a questão da comunidade que são a favor ou contra e do pq dessa ideia ainda não morrer e ser ainda considerado nas futuras atualizações. -->
