<!-- # Stack de Tecnologia do Projeto -->

## Blockchain-alvo

### Opções consideradas

- **Ethereum Sepolia (testnet pública)**
  - **Vantagens:** ampla compatibilidade de ferramentas, carteiras e RPC; maturidade da rede; bom suporte de exploradores.
  - **Desvantagens:** sujeita a variações de disponibilidade de faucet; latência de rede externa.
- **Ethereum Holesky (testnet pública)**
  - **Vantagens:** alinhada com features de protocolo em teste; boa para ensaios de validação de mudanças de rede.
  - **Desvantagens:** mudanças experimentais; testnet em processo de remoção após o fork Fusaka [[1]][holesky-fase-final].
- **Execução local/fork (Anvil/Foundry)**
  - **Vantagens:** velocidade, controle determinístico, sem dependência de faucet; ideal para CI.
  - **Desvantagens:** não valida integração end-to-end em uma testnet pública.

**Escolha:** **Sepolia**, com **execução local (Anvil)** para ciclos de desenvolvimento e CI.

**Motivos:** maturidade e compatibilidade ampla; riscos de mudanças de protocolo em testnets podem afetar demonstrações.

[holesky-fase-final]: https://www.bitget.com/pt/news/detail/12560605023854 "A testnet Holesky da Ethereum entra em sua fase final"

---

## Framework de desenvolvimento

### Opções consideradas

- **Foundry**
  - **Vantagens:** testes e fuzzing nativos muito rápidos; boa integração com pipelines; tooling moderno (forge/cast); fuzzing integrado foi recomendado na avaliação.
  - **Desvantagens:** o ecossistema ainda é menor que o de Hardhat/JS.
- **Hardhat**
  - **Vantagens:** ecossistema rico de plugins (JS/TS); integração simples com ferramentas web3; *experimental* para EOF junto ao `solc`.
  - **Desvantagens:** suíte de testes/fuzzing não é nativa como no Foundry (exige libs adicionais).

**Escolha:** **Foundry** como base (testes, build, fuzzing), mantendo **Hardhat** como apoio quando plugins do ecossistema JS forem convenientes.

**Motivos:** alinhado à toolchain recomendada (Foundry Fuzzing + SAST/DAST), velocidade e integração em CI.

---

## Versão do compilador Solidity e EVM alvo

### Mudanças relevantes (risco de quebra)

- **≥0.8.20**: `PUSH0` habilitado por padrão (Shanghai). Ambientes que não suportam Shanghai podem falhar se não fixarmos a EVM.
- **≥0.8.24 (Cancun)**: suporte a **EIP-1153** (`TSTORE`/`TLOAD`); requer executores/ambientes atualizados.
- **0.8.28**: introduz `transient` (armazenamento transitório); demanda toolchain recente.
- **0.8.29**: suporte **experimental a EOF**; ecossistema ainda em evolução.
- **0.8.30**: `evmVersion` padrão passa a **prague** (Pectra).

### Opções consideradas

- **0.8.19** (pré-Shanghai)
  - **Vantagens:** máxima compatibilidade retro; evita `PUSH0`.
  - **Desvantagens:** fica atrás de correções/otimizador; desalinhado com redes atuais.
- **0.8.26** (linha estável Cancun)
  - **Vantagens:** equilíbrio entre modernidade e compatibilidade de ferramentas (Slither/Echidna/Foundry).
  - **Desvantagens:** sem features mais novas (p.ex., `transient`).
- **0.8.30** (padrão atual)
  - **Vantagens:** alinha com estado da arte do compilador; compatível com Sepolia.
  - **Desvantagens:** `evmVersion` padrão = **prague**; parte da tooling (especialmente execução simbólica/concólica) pode não cobrir plenamente novas instruções/semânticas.

**Escolha:** **Solidity `0.8.30`** com **`evmVersion = "cancun"`** no build.

**Motivos:** Sepolia já suporta Cancun; manter `cancun` como alvo reduz atrito com ferramentas dinâmicas enquanto preserva correções e otimizações recentes do compilador. Como alternativa de "compat máxima", manter perfil **`0.8.26`** (também `cancun`).

### Notas operacionais
- Evitar **`transient`** e **EOF** em produção por ora (usar apenas em branches de P&D).
- Se houver necessidade de compatibilidade com ambientes **pré-Shanghai**, usar **`0.8.19`** ou compilar para 0.8.20+ com **`evmVersion = "paris"`**.

---

## Plataforma de CI/CD

### Opções consideradas

- **Jenkins + Docker**
  - **Vantagens:** controle fino de ambiente e credenciais; paralelismo; fácil isolar scanners (SAST/DAST/SCA) em contêineres.
  - **Desvantagens:** demanda manutenção da infraestrutura.
- **GitHub Actions**
  - **Vantagens:** integração nativa ao repositório; marketplace de actions pronto.
  - **Desvantagens:** runners compartilhados/limitações de rede; menos controle fino do ambiente.
- **GitLab CI**
  - **Vantagens:** plataforma integrada (repo + CI); runners próprios.
  - **Desvantagens:** menos onipresente nos exemplos e integrações do ecossistema web3.

**Escolha:** **Jenkins + Docker** (com execução local via Anvil para testes), publicando resultados e gates.

**Motivos:** necessidade de orquestrar SAST/DAST/SCA como *stages* formais do pipeline e bloquear merge por severidade; os relatórios de pesquisa e a matriz de responsabilidades pressupõem pipeline e gates explícitos.
