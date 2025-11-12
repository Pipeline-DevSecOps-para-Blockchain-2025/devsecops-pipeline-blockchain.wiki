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

### Fluxo alternativo com Docker

1. (Quando aplicável) gere artefatos de build no host:
   ```sh
   forge build --build-info
   ```
2. Crie um volume acessível e replique o repositório para contornar diferenças de UID/GID:
   ```sh
   docker volume create src
   docker run --rm -it -v "$PWD":/src -v src:/dst busybox cp -a /src/. /dst
   docker run --rm -it -v src:/dst busybox chmod -R go=u /dst
   ```
3. Execute o Slither usando a imagem oficial (já inclui `solc`):
   ```sh
   docker run --rm -it -v src:/src
      ghcr.io/crytic/slither slither --ignore-compile /src
   ```
4. Alternativa com a imagem customizada do time (menor, mas também inclui `solc`):
   ```sh
   docker run --rm -it -v src:/src \
      ghcr.io/pipeline-devsecops-para-blockchain-2025/poc-sast-dast-sca/slither --ignore-compile /src
   ```
5. Para armazenar logs fora do volume `src`, acrescente `-v slither-logs:/logs` e redirecione a saída para `/logs/<contrato>.log`.

---

## Resultados e Comparação

Síntese da rodada analisada (`slither .`):

- Cobertura principal: `SideEntranceLenderPool` e `EtherStore` foram inspecionados; dependências (`solady`, `openzeppelin`) geraram a maior parte do ruído.
- Achados que batem com o **GABARITO.md**:
  - Reentrância em `EtherStore.withdraw` (`contracts/vulnerable/ReEntrancy.sol:44-52`). ✔️ Corresponde ao caso SAST-02 do gabarito.
- Divergências em relação ao gabarito:
  - `SideEntranceLenderPool.flashLoan`: o Slither marcou apenas "envio de ETH para destino arbitrário"; **não sinalizou** o problema de balanço inesperado (SWC-132) descrito no gabarito. ➜ _falso negativo_.
  - `ProtectedSideEntranceLenderPool.flashLoan` foi sinalizado com reentrância, embora o gabarito considere essa versão a correção. ➜ _possível falso positivo_ ou correção incompleta.
- Ruídos recorrentes (fora do escopo do gabarito):
  - Uso extensivo de `assembly` e literais longos em `lib/solady/src/utils/SafeTransferLib.sol`.
  - "Write-after-write" em `SafeTransferLib.permit2`, múltiplos `pragma` conflitantes e alertas sobre versões de Solidity com bugs conhecidos.

Estado geral: Slither confirma apenas parte das vulnerabilidades esperadas e produz volume alto de alertas em bibliotecas externas.

---

## Problemas Observados e Mitigações

Problemas
- Ruído elevado proveniente de `solady` (assembly, literais extensos) e de múltiplos `pragma`/versões de Solidity, ofuscando achados do core.
- Falso negativo para SWC-132 em `SideEntranceLenderPool` e possível falso positivo na versão protegida.
- Dead code apontado em `ERC20._mint/_burn` embora o gabarito marque o contrato como limpo.

Mitigações sugeridas
- Filtrar dependências padrão (`--filter-path lib/`) ou ajustar `.slither.json` para ignorar `assembly-usage`, `too-many-digits` e `write-after-write` em libs terceiras.
- Forçar versão única de `solc` com `solc-select use 0.8.26` (ou a major usada pelos contratos-alvo) e parametrizar `--solc-remaps` para reduzir alertas de pragma.
- Criar teste dirigido para SWC-132 (`SideEntranceLenderPool`) ou habilitar detector específico (`functions-that-send-ether-to-arbitrary-destinations` já aciona; complementar com revisão manual de balanço) para evitar falso negativo.
- Revisar a implementação "protegida" de `SideEntrance` à luz do alerta de reentrância; se mantida como canônica, listar como falso positivo na disciplina de triagem.
