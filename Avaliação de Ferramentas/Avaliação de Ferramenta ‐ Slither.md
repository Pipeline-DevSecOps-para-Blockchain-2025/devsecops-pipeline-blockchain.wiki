Este documento consolida o procedimento adotado para utilizar o Slither nos contratos do repositório [`poc-sast-dast-sca`][1], dividindo-se em três partes:

1. **[Instalação e Configuração](#instalação-e-configuração)**
2. **[Resultados e Comparação](#resultados-e-comparação)**
3. **[Problemas Observados e Mitigações](#problemas-observados-e-mitigações)**

[1]: https://github.com/Pipeline-DevSecOps-para-Blockchain-2025/poc-sast-dast-sca "Proof-of-Concept"

---

## Instalação e Configuração

### Pré-requisitos

- Python 3.10+ com `pip` atualizado (`python3 -m pip install --upgrade pip`).
- Compilador Solidity (`solc`) compatível com os `pragma` dos contratos, acessível no `PATH`.
- Acesso ao repositório `poc-sast-contracts`.
- Ferramentas opcionais: Foundry (`forge`) para gerar artefatos e Docker para o fluxo containerizado.

### Instalação local via `pip`

1. Instalar/atualizar o Slither:
   ```sh
   pip install -U slither-analyzer
   ```
2. Validar a instalação:
   ```sh
   slither --version
   ```
3. (Recomendado) manter o Slither dentro de um ambiente virtual dedicado.

### Gerenciamento do `solc`

Utilize `solc-select` para manter as versões necessárias do compilador:
```sh
pip install -U solc-select
solc-select install 0.8.30   # ajuste conforme necessário
solc-select use 0.8.30
solc --version
```
O Slither usará automaticamente o `solc` ativo; instale previamente todas as versões necessárias.

### Execução local e captura de logs

1. Na raiz do repositório `poc-sast-contracts`, crie um diretório de logs:
   ```sh
   mkdir -p logs
   ```
2. Execute o Slither e capture a saída:
   ```sh
   slither . | tee logs/slither-full.log
   ```
   ou, para logs granulares:
   ```sh
   slither contracts/MyContract.sol | tee logs/MyContract.log
   ```
3. Anote o hash do commit analisado e as versões de Slither/`solc` utilizadas em cada rodada para facilitar auditoria posterior.

### Execução no Jenkins (rodada avaliada)

- Imagem: `ghcr.io/pipeline-devsecops-para-blockchain-2025/poc-sast-dast-sca/slither:0.11.3`.
- Preparação (stage Build): `forge build --build-info` e `forge config --json > .forge-config.json` na imagem Foundry (`1.4.4`).
- Comando de análise (stage Slither):
  ```sh
  slither . \
    --ignore-compile \
    --exclude-dependencies \
    --no-fail-pedantic \
    --json reports/slither.json
  ```
  - `--ignore-compile`: reutiliza artefatos gerados pelo Forge.
  - `--exclude-dependencies`: ignora findings em `lib/*` (foco nos contratos do exercício).
  - Saída única agregada em `reports/slither.json`; stashed e arquivada pelo pipeline.

---

## Resultados e Comparação

Rodada: `slither .` sobre o repositório `poc-sast-contracts`; saída agregada em `reports/slither.json` (124 achados brutos).

### Tabela de correspondência com o `contracts/GABARITO.md`

| Contrato (arquivo) | Vulnerabilidade esperada (gabarito) | Achado(s) do Slither | Classificação |
| --- | --- | --- | --- |
| Wallet (`AccessControl.sol`) | Autorização via `tx.origin` (SWC-115) | `tx-origin`, `arbitrary-send-eth` no `transfer` | **TP** (núcleo) + FPs (envio arbitrário, naming, zero-check, interface) |
| PriceOracleManipulation (`PriceOracle.sol`) | Oráculo externo não autenticado (SWC-114) | Apenas otimização (`immutable-states`) | **FN** |
| VulnerableBank (`LogicError.sol`) | Unlock sem checar expiração / invalidação | `unchecked-transfer`, `timestamp`, `reentrancy-benign` | **FN** (nenhum alerta cobre a falha de lógica) |
| SimpleBank (`NoValidation.sol`) | Falta de validação em `withdraw` (SWC-122) | Nenhum alerta | **FN** |
| EtherStore (`ReEntrancy.sol`) | Reentrância em `withdraw` (SWC-107) | `reentrancy-eth` | **TP** |
| Lotto (`UncheckedCall.sol`) | Ignora retorno de `send` (SWC-104) | `unchecked-send` em `sendToWinner` | **TP** (+ FPs: `arbitrary-send-eth`, `uninitialized-state`, `reentrancy-*`) |
| SideEntranceLenderPool (`FlashLoan.sol`) | Confusão depósito vs empréstimo (SWC-132) | `arbitrary-send-eth`; `reentrancy-benign` na versão protegida | **FN** (vuln principal não sinalizada) |
| InsecureMoonToken (`IntegerOverflow.sol`) | Overflow/underflow em `buy`/`sell` (SWC-101) | `low-level-calls`, naming | **FN** |
| GuessTheRandomNumber (`InsecureRandomness.sol`) | Aleatoriedade previsível (SWC-120) | `timestamp` + `incorrect-equality` em `guess` | **TP** (+ FPs: `arbitrary-send-eth`, low-level) |
| Denial (`DenialOfService.sol`) | DoS via `partner.call` (SWC-113) | `unchecked-lowlevel` + `return-bomb` em `withdraw` | **TP** (+ FPs: `arbitrary-send-eth`, `reentrancy-*`, naming) |
| ERC20 (clean) | Sem vulnerabilidade | Dead code/pragma/solc-version | **FP** (ruído esperado em contrato limpo) |

### Métricas (considerando apenas vulnerabilidades do gabarito)

- Verdadeiros Positivos (TP): 5  
- Falsos Negativos (FN): 5  
- Falsos Positivos (FP): 119 (124 achados totais − 5 TPs)  
- Precisão ≈ **4,0%** (5 / 124)  
- Recall ≈ **50%** (5 / 10)  
- F1 Score ≈ **7,4%**

Observação: Se excluirmos avisos informacionais/otimização (naming, const/immutable, pragma), a precisão melhora levemente, mas o recall permanece 50%, pois as 5 FNs são falhas de lógica que o Slither não cobriu.

#### Corte por impacto = "High"

- Achados High no `reports/slither.json`: 16 (principalmente `arbitrary-send-eth` e `unchecked-transfer`).
- TP: 1 (reentrância em `EtherStore.withdraw`).
- FN: 9 (todos os demais casos do gabarito ficam sem cobertura).  
- FP: 15.  
- Precisão ≈ **6,3%** (1 / 16); Recall ≈ **10%** (1 / 10); F1 ≈ **7,7%**.

Conclusão: o corte por impacto reduz volume, mas não melhora de forma significativa — o recall cai muito (perdemos TPs em `tx-origin`, `unchecked-send`, aleatoriedade, DoS etc.) e a precisão sobe só marginalmente.

---

## Problemas Observados e Mitigações

Problemas
- Ruído alto: 124 achados, a maioria informacional/estilo (naming, low-level, solc-version, const/immutable) sobrecarregando a triagem.
- Baixo recall em falhas de lógica/negócio (oracle manipulável, overflow, validação de entrada, flash loan) → 5 FNs.
- FPs em implementações consideradas “corrigidas” (ProtectedSideEntranceLenderPool) e no contrato limpo `ERC20` (dead code/pragma).

Mitigações sugeridas
- Filtrar libs e avisos cosméticos: `slither . --filter-path lib --exclude naming,solc-version,immutable-states,low-level-calls,reentrancy-benign,constable-states` ou configurar `.slither.json` equivalente.
- Rodar detectores focados para lógica financeira que o Slither não cobriu (p.ex. checagem de oráculo, validação de entrada, invariantes de saldo) e complementar com revisão manual/echidna.
- Manter versão única de `solc` para reduzir alertas de `pragma`; registrar a versão usada em cada rodada.
- Marcar em checklist de triagem que alertas de “envio arbitrário” em funções de saque podem ser TP ou ruído; revisar contexto antes de descartar.
