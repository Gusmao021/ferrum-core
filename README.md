# Ferrum Core

**A Core Banking System Built in Rust**

## Sobre o projeto

O Ferrum Core é um projeto colaborativo de desenvolvimento de um Core Banking System, sistema responsável pelas operações fundamentais de um banco digital, utilizando Rust como linguagem principal.

O projeto foi idealizado por quatro estudantes do IBMEC, com o objetivo de aprofundar conhecimentos em desenvolvimento backend, arquitetura de software, bancos de dados, segurança, concorrência e computação em nuvem.

Durante o período de dezembro de 2026 a fevereiro de 2027, a equipe desenvolverá uma aplicação que simula operações bancárias, adotando práticas profissionais de engenharia de software.

O projeto possui finalidade exclusivamente educacional e não realiza movimentações financeiras reais.

## Objetivos

- Aprender e aplicar a linguagem Rust.
- Consolidar conhecimentos de desenvolvimento backend.
- Desenvolver APIs REST.
- Aplicar conceitos de arquitetura de software.
- Trabalhar com bancos de dados relacionais.
- Compreender concorrência e programação assíncrona.
- Garantir a integridade e consistência de operações financeiras.
- Implementar mecanismos de autenticação e autorização.
- Desenvolver testes automatizados.
- Aplicar práticas de DevOps e integração contínua.
- Desenvolver competências de trabalho colaborativo.

Nosso objetivo não é apenas construir um sistema funcional, mas compreender como e por que cada componente funciona.

## Stack tecnológica

| Tecnologia | Finalidade |
|---|---|
| Rust | Linguagem de programação principal |
| Axum | Framework para desenvolvimento de APIs REST |
| Tokio | Runtime assíncrono |
| PostgreSQL | Banco de dados relacional |
| SQLx | Comunicação com o banco de dados |
| Serde | Serialização e desserialização |
| Redis | Cache e processamento de tarefas |
| Argon2 | Hash de senhas |
| JWT | Tokens de autenticação |
| Docker | Conteinerização |
| GitHub Actions | Integração contínua |
| OpenAPI / Swagger | Documentação da API |
| Tracing | Logs e observabilidade |
| k6 | Testes de carga |
| AWS | Infraestrutura e hospedagem |

A stack poderá sofrer alterações durante o desenvolvimento, conforme as necessidades técnicas identificadas pela equipe. Tecnologias auxiliares serão introduzidas progressivamente.

## Arquitetura

O Ferrum Core adotará inicialmente uma arquitetura de monólito modular.

Essa abordagem permite organizar o sistema em módulos com responsabilidades e interfaces bem definidas, mantendo uma única unidade de execução e implantação.

A arquitetura foi escolhida para facilitar o desenvolvimento colaborativo, reduzir a complexidade inicial e preservar a integridade das operações financeiras.

### Módulos do sistema

#### Identity & Accounts

Responsável pela identidade dos usuários, autenticação e gerenciamento de contas bancárias.

- Cadastro de usuários.
- Autenticação e autorização.
- Gerenciamento de sessões.
- Abertura e encerramento de contas.
- Controle de permissões.
- Bloqueio e desbloqueio de contas.

#### Transaction Engine

Responsável pelo processamento e validação das operações financeiras.

- Transferências bancárias.
- Depósitos e saques.
- Validação de saldo.
- Limites de movimentação.
- Controle de concorrência.
- Atomicidade.
- Idempotência.
- Tratamento de falhas transacionais.

#### Ledger & Accounting

Responsável pela integridade dos registros financeiros e contábeis.

- Contabilidade por partidas dobradas.
- Registro de movimentações financeiras.
- Extratos bancários.
- Reconciliação de saldos.
- Relatórios financeiros.
- Auditoria.

#### Risk & Automation

Responsável pela segurança operacional e automação de processos.

- Detecção de operações suspeitas.
- Rate limiting.
- Transferências agendadas.
- Processamento assíncrono.
- Workers e filas de tarefas.
- Notificações.

## Escopo do projeto

### MVP — Minimum Viable Product

- [ ] Cadastro de usuários.
- [ ] Autenticação e autorização.
- [ ] Criação de contas bancárias.
- [ ] Consulta de saldo.
- [ ] Depósitos simulados.
- [ ] Saques simulados.
- [ ] Transferências entre contas.
- [ ] Extratos bancários.
- [ ] Ledger financeiro.
- [ ] Controle de concorrência.
- [ ] Auditoria de operações.
- [ ] Testes automatizados.
- [ ] Documentação da API.

### Funcionalidades avançadas

- [ ] Transferências agendadas.
- [ ] Transferências recorrentes.
- [ ] Sistema de detecção de fraudes.
- [ ] Notificações assíncronas.
- [ ] Cartões virtuais simulados.
- [ ] Simulação de investimentos.
- [ ] Simulação de empréstimos.
- [ ] Integração com Machine Learning.
- [ ] Interface gráfica.

As funcionalidades avançadas serão consideradas somente após a conclusão e validação do núcleo do sistema bancário.

## Princípios de engenharia

O desenvolvimento do Ferrum Core será orientado pelos seguintes princípios:

- Separação de responsabilidades.
- Baixo acoplamento entre módulos.
- Integridade e consistência dos dados.
- Segurança desde a concepção.
- Tratamento explícito de erros.
- Código legível e sustentável.
- Testes automatizados.
- Documentação técnica.
- Desenvolvimento incremental.
- Integração contínua.

As operações financeiras deverão respeitar as propriedades ACID, garantindo atomicidade, consistência, isolamento e durabilidade.

O PostgreSQL será a fonte oficial dos dados financeiros. Informações armazenadas em cache não deverão ser utilizadas como única referência para autorizar operações bancárias.

## Desenvolvimento colaborativo

O projeto será desenvolvido por quatro integrantes, cada um responsável principalmente por um módulo do sistema.

Para permitir o desenvolvimento paralelo e reduzir dependências entre os integrantes, serão utilizados:

- Contratos de API.
- Interfaces entre módulos.
- Mocks.
- Database seeds.
- Ambientes locais independentes.
- Testes unitários e de integração.

Embora cada integrante possua responsabilidades específicas, todos deverão compreender a arquitetura geral e participar das decisões técnicas do projeto.

## Workflow de desenvolvimento

O gerenciamento das atividades será realizado através do GitHub Issues e GitHub Projects.

O fluxo de desenvolvimento seguirá estas etapas:

1. Selecionar uma Issue.
2. Atualizar a branch principal.
3. Criar uma branch específica para a tarefa.
4. Desenvolver e testar a implementação.
5. Realizar commits seguindo o padrão Conventional Commits.
6. Enviar a branch ao GitHub.
7. Abrir um Pull Request.
8. Solicitar a revisão dos outros três integrantes.
9. Realizar as correções necessárias.
10. Incorporar as alterações à main.
11. Encerrar a Issue correspondente.

### Regras de contribuição

- Pushes diretos na branch main não são permitidos.
- Toda implementação deverá estar vinculada a uma Issue.
- Toda funcionalidade deverá possuir sua própria branch.
- Pull Requests exigem três aprovações.
- Discussões e conflitos deverão ser resolvidos antes do merge.
- Testes obrigatórios deverão ser executados antes da integração.
- Nenhuma credencial deverá ser armazenada no repositório.
- Alterações em contratos compartilhados deverão ser comunicadas à equipe.

### Padrão de branches

| Prefixo | Finalidade |
|---|---|
| feat/ | Novas funcionalidades |
| fix/ | Correções |
| docs/ | Documentação |
| refactor/ | Refatoração |
| test/ | Testes |
| chore/ | Configurações e manutenção |
| ci/ | Integração contínua |

### Padrão de commits

O projeto adotará o padrão Conventional Commits.

Exemplos:

- feat: implement user authentication
- fix: prevent negative account balance
- docs: update API specification
- test: add transaction integration tests
- refactor: simplify account service
- chore: configure PostgreSQL
- ci: configure automated tests

## Roadmap

### Dezembro de 2026 — Learning Phase

- [ ] Fundamentos de Rust.
- [ ] Ownership e Borrowing.
- [ ] Lifetimes, Traits e Generics.
- [ ] Tratamento de erros.
- [ ] Programação assíncrona.
- [ ] Tokio.
- [ ] Axum.
- [ ] Desenvolvimento de APIs REST.
- [ ] PostgreSQL e SQLx.
- [ ] Pequenos projetos individuais.

### Janeiro de 2027 — Foundation & Development

- [ ] Definição dos requisitos e regras de negócio.
- [ ] Arquitetura do sistema.
- [ ] Modelagem do banco de dados.
- [ ] Especificação da API.
- [ ] Definição dos contratos entre módulos.
- [ ] Configuração da infraestrutura inicial.
- [ ] Criação de migrations e seeds.
- [ ] Desenvolvimento paralelo dos módulos.
- [ ] Integração contínua.
- [ ] Implementação do MVP.

### Fevereiro de 2027 — Testing & Release

- [ ] Finalização e validação do MVP.
- [ ] Testes de integração.
- [ ] Testes de concorrência.
- [ ] Testes de carga.
- [ ] Revisão de segurança.
- [ ] Otimização de desempenho.
- [ ] Conteinerização.
- [ ] Documentação técnica.
- [ ] Deploy em nuvem, conforme a viabilidade.
- [ ] Apresentação final do projeto.

## Documentação

A documentação técnica será produzida progressivamente durante o desenvolvimento.

| Documento | Finalidade |
|---|---|
| Product Requirements Document | Requisitos e regras de negócio |
| System Design | Arquitetura do sistema |
| Database Design | Modelagem do banco de dados |
| API Specification | Endpoints e contratos da API |
| Module Contracts | Interfaces entre módulos |
| Test Strategy | Estratégia de testes |
| Deployment Guide | Instruções de implantação |

## Ambiente de desenvolvimento

Os requisitos iniciais para participação no projeto são:

- Git.
- Rust e Cargo.
- VS Code com rust-analyzer ou outra IDE compatível com Rust.
- Docker.
- PostgreSQL.
- Postman ou Bruno.

As instruções de instalação, configuração e execução do sistema serão adicionadas após a conclusão do Foundation Sprint.

## Uso de inteligência artificial

Ferramentas de inteligência artificial poderão ser utilizadas como auxílio ao aprendizado, à pesquisa, à revisão de código e à resolução de problemas.

A equipe também contará com Balthazar, um mentor de programação integrado ao servidor do Discord, desenvolvido para orientar os integrantes através de explicações e pistas progressivas.

Nenhum integrante deverá implementar ou aprovar código que não consiga compreender e explicar.

A inteligência artificial deverá complementar o aprendizado, e não substituí-lo.

## Materiais de referência

- [The Rust Programming Language](https://doc.rust-lang.org/book/)
- [Rustlings](https://rustlings.rust-lang.org/)
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
- [Tokio](https://tokio.rs/)
- [Axum](https://docs.rs/axum/)
- [SQLx](https://github.com/launchbadge/sqlx)
- [PostgreSQL](https://www.postgresql.org/docs/)
- [Redis](https://redis.io/docs/)
- [Docker](https://docs.docker.com/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [OWASP](https://owasp.org/)

## Status do projeto

**Fase atual:** Learning Phase — Dezembro de 2026.

O projeto encontra-se em sua fase inicial de aprendizado e preparação. A implementação do sistema bancário está prevista para janeiro de 2027.

## Licença

A licença do projeto será definida coletivamente pelos integrantes.

## Aviso legal

O Ferrum Core é um projeto independente, experimental e exclusivamente educacional. Não constitui uma instituição financeira, não processa dinheiro real e não deve ser utilizado para operações financeiras reais.

---

**FERRUM CORE**

*4 Developers. 1 System. 3 Months.*

Não precisamos construir um banco perfeito. Precisamos construir um sistema que nos obrigue a evoluir como engenheiros de software.