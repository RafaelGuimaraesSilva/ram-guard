---
name: ram
description: Use antes de rodar qualquer comando pesado (typecheck, tsc, build, next dev, make test, suíte de verificação, puppeteer) ou de despachar subagente que vá rodá-los, e quando o usuário falar em RAM, memória, máquina travando ou "estourar". Feita para máquina com pouca RAM e várias tarefas ou sessões ao mesmo tempo.
---

# ram

A máquina tem 13 GB. Um `tsc` da `api/` passa de 5 GB; dois juntos derrubam a sessão.
Todo comando pesado passa pelo guarda, em qualquer sessão e em qualquer worktree:

```bash
~/.claude/skills/ram/ram run <rótulo> -- <comando>
```

O guarda: estima pelo pico já medido daquele rótulo (6000 MB se nunca rodou), põe
tarefa de 2 GB ou mais numa fila única da máquina, espera a memória disponível
cobrir a estimativa mais 1500 MB de reserva, roda com teto de memória e sem swap
(se passar, morre só a tarefa, saída 137), e grava o pico em `~/.cache/ram-guard/ram.log`.

- `ram status`: memória, pressão, maiores processos e a fila. Olhe antes de despachar subagente.
- `ram medidas`: pico e duração medidos de cada rótulo.

## Rótulos

Use sempre os mesmos, para a estimativa valer: `api-tsc`, `api-lint`, `web-tsc`,
`web-lint`, `estoque-tsc`, `pctv-tsc`, `verificar-pr`, `web-dev`, `web-build`, `puppeteer`.

```bash
cd api && ~/.claude/skills/ram/ram run api-tsc -- bun run typecheck
cd web && ~/.claude/skills/ram/ram run web-tsc -- corepack pnpm type-check
~/.claude/skills/ram/ram run verificar-pr -- make verificar-pr
```

## Regras

- Nunca `tsc`, `make test-*`, `make verificar-pr` ou `next build` fora do guarda.
- Subagente que roda verificação recebe esta regra no prompt, com o comando pronto.
- Saída 75: não coube em 30 min. Rode `ram status`, veja quem segura a memória e avise o usuário. Não force.
- Saída 137: a tarefa passou do teto. Não rode de novo igual; investigue.
- `make dev` sobe quatro servidores: derrube antes de typecheck, ou suba só a ponta que precisa.
