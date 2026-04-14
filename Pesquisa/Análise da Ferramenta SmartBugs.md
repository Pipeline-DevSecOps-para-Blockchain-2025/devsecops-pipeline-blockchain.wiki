# Detalhamento Técnico: SmartBugs

## 1. Introdução e Contexto
O **SmartBugs** [[1]](#ref-1) é um framework de análise para contratos inteligentes Ethereum que fornece uma interface uniforme para executar múltiplas ferramentas de detecção de vulnerabilidades. Diferente de ferramentas como Slither, Echidna ou Mythril, o SmartBugs **não deve ser tratado como um scanner único**, mas como uma camada de **orquestração, comparação e normalização de resultados**.

Segundo a documentação oficial, o SmartBugs suporta dezenas de ferramentas, múltiplos modos de análise e entradas em código Solidity, bytecode de deploy e bytecode de runtime [[1]](#ref-1). Essa característica o torna especialmente útil em contextos acadêmicos, auditorias comparativas e execuções em lote.

## 2. Fundamentação Técnica

### 2.1. Framework de Orquestração
O principal valor do SmartBugs está em encapsular diferentes analisadores em Docker e executá-los por meio de uma interface comum [[1]](#ref-1). Isso reduz o esforço de instalar manualmente ferramentas heterogêneas, que normalmente possuem dependências, versões de compilador e formatos de saída distintos.

Na prática, o SmartBugs atua como uma camada acima das ferramentas de segurança. Ele pode executar, por exemplo, Slither, Mythril, Solhint, Securify, Manticore e outras ferramentas suportadas [[1]](#ref-1). Por isso, sua função é diferente da função de um scanner especializado.

### 2.2. Modos de Análise
O SmartBugs pode analisar diferentes representações de contratos:
- **Código-fonte Solidity:** adequado para ferramentas SAST e linters.
- **Bytecode de deploy:** útil para análises mais próximas do artefato que será implantado.
- **Bytecode de runtime:** relevante para estudos de contratos já implantados ou comportamento pós-deploy.

Essa flexibilidade é importante para auditorias, mas também aumenta o custo operacional quando comparada à execução direta de uma única ferramenta no CI.

### 2.3. Execução Paralela, Reprodutibilidade e Resultados
A documentação oficial destaca suporte a execução paralela, retomada de execuções interrompidas e normalização de saída [[1]](#ref-1). O SmartBugs também permite gerar resultados em JSON, SARIF e CSV por meio dos utilitários `reparse` e `results2csv` [[2]](#ref-2).

Exemplo de uso documentado:

```console
./smartbugs -t mythril -f samples/*.sol --processes 2 --mem-limit 4g --timeout 600
```

Esse modelo é útil para análises em lote, mas em uma pipeline diária pode aumentar a duração do feedback, principalmente quando várias ferramentas pesadas são executadas em sequência.

## 3. Integração em Pipeline DevSecOps

### 3.1. Uso Recomendado
Para o projeto, o SmartBugs deve ser classificado como ferramenta **complementar de auditoria comparativa**, não como componente obrigatório da pipeline principal.

Uso recomendado:
- **Auditoria mensal:** comparar resultados de múltiplas ferramentas em contratos-chave.
- **Pré-release:** executar uma rodada mais ampla antes de deploys importantes.
- **Pesquisa e benchmark:** medir cobertura, recall, falsos positivos e desempenho entre ferramentas.
- **Validação de toolchain:** testar se novas ferramentas candidatas agregam valor antes de integrá-las diretamente ao CI.

### 3.2. Uso Não Recomendado
O SmartBugs **não deve ser usado como gate obrigatório em todo Pull Request**.

**Motivo:** ele adiciona uma camada de orquestração que pode duplicar ferramentas já integradas diretamente, como Slither ou Solhint. Além disso, a execução de múltiplos analisadores aumenta tempo de pipeline, consumo de Docker, uso de CPU/memória e complexidade de triagem. Como algumas ferramentas suportadas podem ter ritmos diferentes de manutenção, o resultado consolidado pode misturar achados modernos com alertas de ferramentas legadas.

## 4. Avaliação Crítica

| Critério Técnico | Avaliação | Justificativa |
| :--- | :--- | :--- |
| **Cobertura** | Alta | Permite executar múltiplas ferramentas com abordagens diferentes. |
| **Facilidade de instalação** | Moderada | Depende de Docker e Python 3; a instalação é mais pesada que usar uma única ferramenta [[3]](#ref-3). |
| **Uso em CI diário** | Baixo/Moderado | Pode aumentar muito o tempo de feedback e duplicar etapas já cobertas por scanners diretos. |
| **Uso em auditoria** | Alto | Excelente para comparação de ferramentas, execução em lote e produção de resultados normalizados. |
| **Padronização de resultados** | Alta | Suporta parsing, JSON, SARIF e CSV, facilitando análises posteriores [[2]](#ref-2). |
| **Risco operacional** | Médio | A qualidade final depende das ferramentas executadas, suas versões e seus parsers. |

## 5. Comparação com Integração Direta

| Estratégia | Vantagem | Limitação | Uso Recomendado |
| :--- | :--- | :--- | :--- |
| **Executar Slither diretamente** | Feedback rápido e controle fino do gate. | Menor comparação automática com outras ferramentas. | CI obrigatório. |
| **Executar Foundry/Echidna diretamente** | Melhor controle sobre testes e invariantes. | Exige configuração própria por ferramenta. | CI/PR e campanhas de fuzzing. |
| **Executar SmartBugs** | Orquestra várias ferramentas e normaliza resultados. | Mais pesado, mais lento e menos adequado para feedback diário. | Auditoria comparativa e pré-release. |

## 6. Decisão para o Projeto

O SmartBugs deve ser mantido como **possibilidade complementar**, principalmente para auditorias comparativas. Ele **não entra na toolchain principal obrigatória** neste momento.

Decisão proposta:

1.  **Não usar como gate diário:** manter Slither, Foundry, Echidna e Trivy integrados diretamente.
2.  **Usar em auditorias pontuais:** executar SmartBugs quando houver necessidade de comparar múltiplos motores.
3.  **Usar para benchmark:** medir se ferramentas ainda não adotadas agregam valor real antes de entrar na pipeline.
4.  **Evitar dependência operacional:** não tornar o SmartBugs um ponto central da arquitetura, pois ele depende da saúde e compatibilidade das ferramentas empacotadas.

## 7. Recomendações de Execução

Caso seja avaliado em uma PoC, recomenda-se:

- Executar inicialmente apenas com um subconjunto de ferramentas já relevantes para o projeto, como Slither, Mythril sob demanda e Solhint.
- Definir `--timeout`, `--mem-limit` e `--processes` para evitar travamento do runner.
- Exportar resultados em SARIF/JSON para comparação posterior.
- Não bloquear merge automaticamente com resultados agregados antes de uma fase de calibração manual.
- Comparar os achados com o gabarito do projeto e com os resultados individuais de Slither, Foundry, Echidna e Trivy.

## 8. Conclusão

O SmartBugs é uma ferramenta valiosa para **pesquisa, benchmark e auditoria comparativa**, especialmente quando o objetivo é executar múltiplas ferramentas sobre o mesmo conjunto de contratos. Para uma pipeline DevSecOps de feedback rápido, entretanto, a integração direta das ferramentas principais continua mais adequada.

Assim, o SmartBugs deve ser tratado como **ferramenta complementar em avaliação**, útil para rodadas especiais de auditoria, mas não como substituto da toolchain principal.

## Bibliografia de Referência

* <a id="ref-1"></a>**SmartBugs.** *SmartBugs: A Framework for Analysing Ethereum Smart Contracts*. Disponível em: <https://github.com/smartbugs/smartbugs>
* <a id="ref-2"></a>**SmartBugs Docs.** *Usage*. Disponível em: <https://github.com/smartbugs/smartbugs/blob/master/doc/usage.md>
* <a id="ref-3"></a>**SmartBugs Docs.** *Installation*. Disponível em: <https://github.com/smartbugs/smartbugs/blob/master/doc/installation.md>
* <a id="ref-4"></a>**SmartBugs Wiki.** *The Command Line Interface*. Disponível em: <https://github.com/smartbugs/smartbugs/wiki/The-command-line-interface>
* <a id="ref-5"></a>**SmartBugs.** *Official Website*. Disponível em: <https://smartbugs.github.io/>
* <a id="ref-6"></a>**di Angelo, M.; Durieux, T.; Ferreira, J. F.; Salzer, G. (2023).** *SmartBugs 2.0: An Execution Framework for Weakness Detection in Ethereum Smart Contracts*. Disponível em: <https://github.com/smartbugs/smartbugs/blob/master/doc/academia.md>
