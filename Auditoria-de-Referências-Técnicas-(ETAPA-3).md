---

# Auditoria de Referências Técnicas (DevSecOps)

## 1. Objetivo e Escopo
O objetivo desta análise é identificar e selecionar referências de alta qualidade para guiar a integração do pipeline DevSecOps focado em Smart Contracts. Utilizamos uma **Matriz de Decisão Quantitativa** para priorizar documentos que ofereçam suporte prático (scripts, comandos e configurações reais), eliminando bibliografia puramente teórica ou obsoleta.

## 2. Metodologia de Avaliação
Cada referência foi pontuada de **0 (Não atende)** a **2 (Atende totalmente)** em sete critérios:

*   **C1: Aplicabilidade ao Pipeline:** Fornece comandos CLI ou lógica de CI/CD?
*   **C2: Uso em Ambientes Reais:** Trata de cenários fora do "localhost" (testnets, automação)?
*   **C3: Compatibilidade Solidity/Blockchain:** É específico para Smart Contracts e EVM?
*   **C4: Cobertura SAST/DAST/SCA:** Aborda as ferramentas selecionadas na Fase 2?
*   **C5: Reprodutibilidade Técnica:** É fácil replicar os exemplos no nosso ambiente?
*   **C6: Atualidade Tecnológica:** Reflete as versões atuais (ex: Solidity 0.8.x)?
*   **C7: Apoio à Decisão Técnica:** Ajuda a decidir quando o build deve falhar ou passar?

**Regra de Corte:**
*   **SOMA ≥ 8:**  **Aceita (Referência Obrigatória para Implementação)**
*   **SOMA < 8:**  **Rejeitada (Leitura Opcional ou Descartada)**

## 3. Matriz de Decisão Consolidada

| ID | Referência | Ano | Fonte | C1 | C2 | C3 | C4 | C5 | C6 | C7 | SOMA | STATUS | OBSERVAÇÕES |
|:--:|:---|:---:|:---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:---:|:---|
| 1 | CI for Smart Contracts | 2021 | Medium | 2 | 1 | 2 | 2 | 1 | 0 | 2 | **10** | **TRUE** | Boa lógica de teste, embora a fonte seja blog. |
| 2 | Pipeline Struct | 2025 | IEEE | 1 | 2 | 1 | 1 | 2 | 0 | 0 | **7** | **FALSE** | Útil apenas como exemplo visual de arquitetura. |
| 3 | Enhancing SC Security DevSecOps | 2025 | IEEE | 2 | 2 | 2 | 2 | 1 | 2 | 1 | **12** | **TRUE** | **Referência Ouro.** Estado da arte e ferramentas. |
| 4 | Blockchain CI/CD Framework Cloud | 2024 | Arxiv | 1 | 1 | 0 | 1 | 0 | 2 | 2 | **7** | **FALSE** | Foco em Cloud geral; cita trabalhos antigos. |
| 5 | NIST SP 800-204D | 2024 | NIST | 2 | 2 | 0 | 2 | 1 | 2 | 2 | **11** | **TRUE** | Guia para ambiente corporativo e governança. |
| 6 | DevSecOps - Seguranc¸a Contínua | 2022 | SBC | 2 | 1 | 0 | 2 | 2 | 1 | 2 | **10** | **TRUE** | Excelente escrita técnica de pipeline (IFF). |
| 7 | Blockchain-Enabled Audit Pipeline | 2025 | IJRASET | 2 | 1 | 2 | 1 | 1 | 2 | 2 | **11** | **TRUE** | Foco em salvar hashes de teste na blockchain. |
| 8 | Master Thesis: SC and DevSecOps | 2023 | Polito | 2 | 2 | 1 | 2 | 1 | 2 | 2 | **12** | **TRUE** | Uso de HSM, PKCS#11 e Webhooks. |
| 9 | Automated Vuln. Detection DNN | 2023 | Texas | 1 | 1 | 2 | 2 | 0 | 2 | 1 | **9** | **TRUE** | Base para análise de bytecode via IA. |
| 10 | SBOM for Real-Time Detection | 2023 | IJSRCE | 1 | 1 | 2 | 2 | 1 | 2 | 2 | **11** | **TRUE** | Foco total em SCA (Syft/Trivy) e SBOM. |
| 11 | DevOps for Ethereum SC | 2021 | Vienna | 2 | 2 | 2 | 2 | 2 | 1 | 1 | **12** | **TRUE** | **Referência Base.** Mapeia o fluxo clássico. |

## 4. Análise de Reprodutibilidade (C5)
Abaixo, justificamos a pontuação para itens que receberam **nota 0** no critério de **Reprodutibilidade Técnica (C5)**, indicando que não serão usados para "copiar código", mas sim para fundamentação teórica:

*   **ID 9 (Análise de Bytecode via IA):** Recebeu nota 0 em C5 pois baseia-se em um modelo de Deep Learning proprietário desenvolvido em ambiente acadêmico. Não há um repositório público simplificado para replicação direta dos resultados de detecção no nosso pipeline atual.

## 5. Recomendações de Uso para a Equipe

1.  **Para configurar o Pipeline (YAML/Actions):** Utilizar preferencialmente os **IDs 6 e 11**.
2.  **Para definir Security Gates (Pass/Fail):** Seguir as normas do NIST no **ID 5** e os fluxos do **ID 3**.
3.  **Para Segurança de Chaves (Deploy):** Consultar a tese do Politecnico di Torino (**ID 8**) sobre integração com HSM.
4.  **Para Auditoria do Processo:** Implementar a lógica de salvamento de logs em blockchain baseada no **ID 7**.

## Links
[Tabela no google sheets para seleção da literatura na etapa 3](https://docs.google.com/spreadsheets/d/1GR91qLDcJXd7bdlQ7M_0n0XUYAiYFUYGs1ZAxEW2nLw/edit?gid=0#gid=0)

outros trabalhos de interesse:

1. https://github.com/hzysvilla/Academic_Smart_Contract_Papers
2. https://github.com/maxwoe/sc-devops
3. https://github.com/maxwoe/sc-devops-knowledge-sources
---
*Wiki atualizada em 16/02/2026. Todos os PDFs aceitos estão disponíveis na pasta compartilhada do Zotero.*