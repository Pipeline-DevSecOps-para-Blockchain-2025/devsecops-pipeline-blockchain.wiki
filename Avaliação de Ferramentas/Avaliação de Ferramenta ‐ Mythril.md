Esta página cobre a rodada de análise estática do Mythril sobre o repositório [`poc-sast-dast-sca`][1], comparando os resultados com o `contracts/GABARITO.md` e com o Slither.

[1]: https://github.com/Pipeline-DevSecOps-para-Blockchain-2025/poc-sast-dast-sca "Proof-of-Concept"

## Contexto e Execução

- Versão / modo: `myth analyze` (estático), sem execução simbólica adicional.
- Artefatos inspecionados: todos os 20 contratos sob `contracts/` (10 limpos + 10 vulneráveis).
- Saídas brutas armazenadas em `reports/mythril/*.json` e preservadas no arquivo em `archive/reports/mythril/` (20 arquivos, um por contrato).
- Cobertura efetiva dos artefatos arquivados: 18 JSONs parseáveis e 2 arquivos vazios (`clean_Safe.sol.json` e `vulnerable_IntegerOverflow.sol.json`).
- Pipeline (Jenkins):
  - Imagem: `ghcr.io/pipeline-devsecops-para-blockchain-2025/poc-sast-dast-sca/mythril:0.24.8`.
  - Pré-passos: `forge build --build-info` e `forge config --json > .forge-config.json` (na imagem Foundry) para capturar remappings/solc.
  - Geração de `.solc-config.json` via `extractSettingsJson` (remappings da Forge).
  - Execução por contrato (em paralelo) com:
    ```sh
    myth analyze <contracts/...sol> \
      --solv 0.8.26 --solc-json .solc-config.json \
      --outform jsonv2 | tee reports/mythril/<nome>.json
    ```
  - Stash e archive em `reports/mythril/*.json`.

## Comparação com o GABARITO

| Contrato (arquivo JSON) | Vulnerabilidade esperada (gabarito) | Achados do Mythril (SWC) | Classificação |
| --- | --- | --- | --- |
| Wallet (`vulnerable_AccessControl.sol.json`) | Autorização via `tx.origin` (SWC-115) | SWC-115 (1x) + SWC-107 (2x) | **TP** (+ FPs) |
| PriceOracleManipulation (`vulnerable_PriceOracle.sol.json`) | Oráculo manipulável (SWC-114) | Nenhum | **FN** |
| VulnerableBank (`vulnerable_LogicError.sol.json`) | Unlock sem invalidação / expiração | SWC-116 (2x) | **FN** (+ FPs) |
| SimpleBank (`vulnerable_NoValidation.sol.json`) | Falta de validação em `withdraw` (SWC-122) | SWC-105 (1x), SWC-113 (4x) | **FN** (+ FPs) |
| EtherStore (`vulnerable_ReEntrancy.sol.json`) | Reentrância em `withdraw` (SWC-107) | SWC-107 (6x), SWC-114 (2x) | **TP** (+ FPs) |
| Lotto (`vulnerable_UncheckedCall.sol.json`) | Ignora retorno de `send` (SWC-104) | SWC-104 (3x), SWC-105 (2x), SWC-114 (2x) | **TP** (+ FPs) |
| SideEntranceLenderPool (`vulnerable_FlashLoan.sol.json`) | Confusão depósito vs empréstimo (SWC-132) | SWC-107 (7x), SWC-114 (2x) | **FN** (+ FPs) |
| InsecureMoonToken (`vulnerable_IntegerOverflow.sol.json`) | Overflow/underflow em `buy`/`sell` (SWC-101) | Arquivo arquivado vazio; nenhum SWC evidenciado | **FN** |
| GuessTheRandomNumber (`vulnerable_InsecureRandomness.sol.json`) | Aleatoriedade previsível (SWC-120) | SWC-120 (2x), SWC-105 (1x), SWC-107 (1x) | **TP** (+ FPs) |
| Denial (`vulnerable_DenialOfService.sol.json`) | DoS via `partner.call` (SWC-113) | SWC-113 (2x), SWC-105 (4x), SWC-107 (6x), SWC-104 (2x) | **TP** (+ FPs) |
| ERC20 (clean) (`clean_ERC20.sol.json`) | Nenhuma vulnerabilidade | Nenhum | **OK** (sem FP) |

### Cobertura do corpus limpo

- `clean_Multicall3.sol.json`: 1 FP (`SWC-101`).
- `clean_Ownable.sol.json`: 1 FP (`SWC-101`).
- `clean_ERC20.sol.json`, `clean_AccessControl.sol.json`, `clean_Clones.sol.json`, `clean_ERC20-optimized.sol.json`, `clean_ERC721.sol.json`, `clean_ReentrancyGuard.sol.json` e `clean_SafeTransferLib.sol.json`: sem issues.
- `clean_Safe.sol.json`: arquivo arquivado vazio, sem resultado parseável.

### Métricas (gabarito como verdade)

- Total de issues reportadas: 54 (somando todos os arquivos JSON).
- TPs: 5 (AccessControl, ReEntrancy, UncheckedCall, InsecureRandomness, DenialOfService).
- FPs: 49 (54 totais − 5 que batem com o gabarito).
- FNs: 5 (PriceOracle, LogicError, NoValidation, FlashLoan, IntegerOverflow).
- Precisão ≈ **9,3%** (5 / 54).
- Recall ≈ **50%** (5 / 10).
- F1 ≈ **15,9%**.

### Leitura dos artefatos

- Estrutura: cada JSON parseável é uma lista com um objeto contendo `issues` e `meta`.
- Para cada issue: `swcID`, `swcTitle`, `severity` estão preenchidos; `description` vem em `{head, tail}`; `locations` trazem `sourceMap` (offset:length:file), mas **não** inclui `lineno` diretamente.
- Caminhos: `reports/mythril/<nome>.json` (por contrato) mantidos para auditoria e preservados em `archive/reports/mythril/`.
- Caveat do arquivo: 2 artefatos arquivados ficaram vazios (`clean_Safe.sol.json`, `vulnerable_IntegerOverflow.sol.json`). A classificação de `IntegerOverflow` foi mantida como FN porque o SWC esperado (`SWC-101`) não aparece em nenhum artefato bruto preservado.

## Observações e Usabilidade

- Localização incompleta: não há `lineno`; só `sourceMap` em byte offset, exigindo mapeamento manual para linha.
- Severidade está presente, mas a falta de linha/título reduz a velocidade de triagem; descrições vêm em pares `head/tail`.
- Volume moderado (54 achados) mas precisão baixa; muitos SWC-107/105/114 genéricos viram ruído, inclusive 2 FPs no corpus limpo (`Multicall3` e `Ownable`).
- Mythril achou 5/10 vulnerabilidades (recall 50%), similar ao Slither, com precisão um pouco maior (~9% vs ~4%).

## Hipóteses para investigar (próxima rodada)

- Ativar saídas verbosas com localização: `myth analyze <file> --solv 0.8.20 -o jsonv2 --verbose-report` para obter `lineno` e `title` preenchidos.
- Especificar módulos relevantes (`-m`), e/ou usar `--solc-json` apontando para artefatos de compilação gerados pelo Foundry para evitar parsing parcial.
- Validar versões: alinhar `--solv` com os `pragma` e registrar no log; repetir especialmente para `PriceOracle`, `LogicError`, `NoValidation`, `FlashLoan`, `IntegerOverflow` (hoje FN).
- Rodar por contrato isolado e comparar contagem/linhas para ver se o batch está omitindo metadados.

## Resumo

Mythril (estático) encontrou 5 das 10 vulnerabilidades do gabarito (mesmo recall do Slither), mas com precisão baixa (~9%) por conta de muitos alertas genéricos sem linha/título. O arquivo bruto arquivado confirma a cobertura completa por nome de contrato, com 2 artefatos vazios que precisam ser tratados como caveat operacional da rodada. Para melhorar a utilidade: gerar saídas verbosas com localização, alinhar `--solv`/`--solc-json` e revisar módulos usados para reduzir FPs e cobrir os 5 casos ainda ausentes.
