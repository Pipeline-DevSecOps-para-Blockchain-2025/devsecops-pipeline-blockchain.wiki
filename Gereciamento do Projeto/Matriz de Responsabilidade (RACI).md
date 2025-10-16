<!-- # Matriz de Responsabilidade (RACI) -->

| Entregável / Fase | Gerente de <br/> Projeto | Especialista em <br/> Segurança | Especialista em <br/> Desenvolvimento Blockchain | Especialista em <br/> DevOps | Mentores |
| :------------------------------- | :-: | :-: | :-: | :-: | :-: |
| Prospecção de Ferramentas        |  C  |  A  |  C  |  C  |  C  |
| Provas de Conceito (PoC)         |  R  |  R  |  A  |  C  |  I  |
| Implementação do Pipeline CI/CD  |  C  |  C  |  C  | A/R |  C  |
| Quality Gates & Testes           |  C  |  A  |  R  |  R  |  I  |
| Estudo de Caso                   |  R  |  C  |  A  |  R  |  I  |
| Documentação Final               |  A  |  R  |  R  |  R  |  C  |
| Apresentação Final               |  A  |  R  |  R  |  R  |  C  |

## Papéis

- **Gerente de Projeto**: Define escopo, entregáveis, cronograma e critérios de sucesso; coordena tarefas e governança; garante integração e publicação final.
- **Especialista em Segurança**: Lidera prospecção e qualificação de ferramentas; configura SAST/DAST/SCA; analisa resultados e parametriza quality gates.
- **Especialista em Desenvolvimento Blockchain**: Disponibiliza projetos Solidity para POCs; define ambiente/frameworks; contribui no pipeline e lidera o estudo de caso.
- **Especialista em DevOps**: Projeta e implementa o pipeline CI/CD; integra ferramentas de segurança; automatiza execuções/gatilhos; opera Jenkins/Docker.
- **Mentores**: Orientam método e escopo; exigem qualificação estruturada de ferramentas; priorizam riscos (ex.: EIP-3540); promovem gestão/visibilidade do projeto.

## Responsabilidades

- **R** - *Responsável (Responsible)*: Aquele(s) que executa(m) a tarefa. É quem efetivamente realiza o trabalho. Pode haver mais de um responsável por atividade.
- **A** - *Aprovador (Accountable)*: O único responsável final pela correta e completa entrega da tarefa. É quem aprova o trabalho finalizado e delega as atividades. Idealmente, deve haver apenas um Aprovador por tarefa.
- **C** - *Consultado (Consulted)*: Aquele(s) cuja opinião é solicitada (geralmente especialistas no assunto). A comunicação é de via dupla.
- **I** - *Informado (Informed)*: Aquele(s) que são mantidos atualizados sobre o progresso da tarefa. A comunicação é de via única.

Fonte: [Wikipedia](https://en.wikipedia.org/wiki/Responsibility_assignment_matrix)
