# SPEC 002 — Plano executável dos incrementos

## Status

- **Iniciativa agregadora:** SPEC 002 — `EM_ESPECIFICACAO`
- **Atualização:** 2026-08-14
- **Implementação acumulada:** 002-A1 e 002-A2 concluídos; 002-A3 em correção
- **Avanço automático:** não
- **Próxima spec principal:** SPEC 003 — `BLOQUEADA`

Este diretório decompõe a SPEC 002 em incrementos pequenos, ordenados e
verificáveis. O documento
`../002-identity-access-multiempresa.md` permanece a fonte agregadora para o
contexto, a linguagem ubíqua e os critérios da iniciativa. Em caso de conflito,
prevalecem `AGENTS.md`, `EXECUTAR.md`, a SPEC principal e as ADRs aceitas, nessa
ordem.

## Incrementos e estados

| Incremento | Documento | Estado atual | Dependência de execução |
|---|---|---|---|
| 002-A | `002-a-persistencia-migrations.md` | `EM_IMPLEMENTACAO` | 002-A1 e 002-A2 concluídos; somente a correção da 002-A3 está autorizada; 002-A4 bloqueada |
| 002-B | `002-b-autenticacao-sessoes.md` | `BLOQUEADA` | 002-A concluída e decisões de autenticação aprovadas |
| 002-C | `002-c-empresas-memberships.md` | `BLOQUEADA` | 002-B concluída e regras cadastrais aprovadas |
| 002-D | `002-d-rbac-permissoes.md` | `BLOQUEADA` | 002-C concluída e matriz RBAC aprovada |
| 002-E | `002-e-administracao-auditoria.md` | `BLOQUEADA` | 002-D concluída e gates de bootstrap/auditoria aprovados |
| 002-F | `002-f-frontend-login-tenant.md` | `BLOQUEADA` | contratos B–E estáveis e validados |
| 002-G | `002-g-hardening-seguranca.md` | `BLOQUEADA` | 002-A–F implementadas e em validação |

## Fluxo de dependência

```text
002-A -> 002-B -> 002-C -> 002-D -> 002-E
                                   |       |
                                   +------>002-F -> 002-G
```

O diagrama expressa ordem mínima, não autorização. Cada incremento exige uma
execução específica, atualização prévia de seu estado e confirmação de que os
gates de entrada foram atendidos.

## Estado atual da 002-A

Os spikes encerraram os gates experimentais de seleção de Kysely e da mecânica
arquitetural de RLS. Eles continuam válidos como evidência experimental, mas não
comprovam a implementação definitiva no schema governado. As decisões humanas
posteriores encerraram também os gates de e-mail e governança do schema:

1. `email_original`/`email_normalized` com normalização central e unicidade;
2. checksum SHA-256 sobre canonicalização UTF-8 `v1`, com metadados completos;
3. mapeamentos exatos de dinheiro, UUID, timestamp e JSON;
4. migrations como fonte de verdade e `db:verify` fail-closed para catálogo
   PostgreSQL.

`PEND-002-008` e `PEND-002-009` estão encerradas. A execução autorizada de
002-A1 entregou a infraestrutura Kysely, tipos exatos, migrator separado e
checksum SHA-256/canonicalização `v1`. A 002-A2 entregou os schemas/tabelas
iniciais de identidade e tenancy, constraints, índices e migrations
versionadas, com validação PostgreSQL 14 e SQLite auxiliar.

A auditoria de 2026-08-14 concluiu que o commit `dd6d632` não constitui
evidência suficiente de conclusão da 002-A3. Os artefatos candidatos ali
introduzidos não comprovam roles, grants, pools, repositories ou RLS definitivos,
e a migration `0007` atual é considerada inválida até ser substituída no fluxo
governado. Assim, a 002-A permanece `EM_IMPLEMENTACAO`, com 002-A3
`EM_CORRECAO`. A próxima execução autorizada é exclusivamente essa correção;
o estado de 002-A4, de cada incremento 002-B–G e da SPEC 003 permanece
`BLOQUEADA`. `PEND-002-010` continua aberta para performance RLS, PgBouncer e
failover, sem servir como evidência da implementação definitiva.

## Rastreabilidade arquitetural

| Tema | Decisão/evidência |
|---|---|
| persistência | ADR 0004 e spike `spec-002-kysely-persistence.md` |
| sessão e tokens | ADR 0005 |
| tenancy, RBAC e RLS | ADR 0006; spike `spec-002-postgres-rls.md` apenas como evidência experimental |
| banco oficial | ADR 0002 — PostgreSQL 14; SQLite apenas auxiliar |
| arquitetura | ADR 0001 — monólito modular; ADR 0003 — API própria |

## Regras comuns de execução

- domínio não importa Kysely, driver, Fastify, cookie ou tipos de tabela;
- backend deriva e valida identidade, empresa ativa e autorização;
- autorização e isolamento negam por padrão;
- `TenantContext` e `PlatformContext` nunca são intercambiáveis;
- migrations aplicadas são imutáveis e executadas fora do startup da API;
- PostgreSQL 14 é obrigatório para evidência final de persistência,
  concorrência e isolamento;
- SQLite não comprova RLS nem equivalência operacional;
- nenhum incremento avança a SPEC 003 automaticamente;
- produção, migração do legado e commit exigem autorizações próprias.

## Definition of Ready por incremento

Um incremento só pode mudar para `PRONTA_PARA_IMPLEMENTAR` quando:

- dependências anteriores estiverem concluídas;
- decisões críticas de seu campo estiverem registradas na SPEC/ADR;
- escopo, fora de escopo, contratos e migrations conceituais estiverem
  consistentes;
- testes e gate de saída forem executáveis e verificáveis;
- não houver bloqueio crítico em `docs/qa/pendencias.md`;
- o responsável aprovar explicitamente a prontidão documental.

O estado `PRONTA_PARA_IMPLEMENTAR` não autoriza código por si só. O início da
execução ainda exige uma instrução explícita em modo `implementation` para o
incremento ativo.

## Definition of Done por incremento

Além dos critérios próprios, todo incremento implementado deve apresentar
lint, limites arquiteturais, typecheck, testes, build, auditoria de secrets e
documentação aprovados. Persistência e isolamento exigem PostgreSQL 14. O estado
somente muda após as evidências serem registradas; conclusão não autoriza o
incremento seguinte.
