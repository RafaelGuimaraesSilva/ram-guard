# ram-guard

Guarda de memória para rodar várias tarefas pesadas numa máquina com pouca RAM
sem travar tudo. Nasceu num notebook de 13 GB com várias sessões do Claude Code
rodando `tsc` ao mesmo tempo.

## O que faz

```bash
ram run <rótulo> -- <comando>
```

- Estima a memória pelo pico já medido daquele rótulo (6000 MB na primeira vez).
- Tarefa de 2 GB ou mais entra numa fila única da máquina: uma por vez, em qualquer terminal, sessão ou worktree.
- Espera a memória disponível cobrir a estimativa mais 1500 MB de reserva.
- Roda num escopo do systemd com teto de memória e sem swap. Se passar do teto, morre só a tarefa (saída 137).
- Grava pico, duração e saída em `~/.cache/ram-guard/ram.log`.

```bash
ram status     # memória, pressão, maiores processos, fila
ram medidas    # pico e duração medidos de cada rótulo
```

## Instalar

Precisa de Linux com systemd e cgroup v2 (`systemd-run --user`), `flock` e `awk`.

Como skill do Claude Code:

```bash
git clone git@github.com:RafaelGuimaraesSilva/ram-guard.git ~/.claude/skills/ram
```

Só o comando, fora do Claude:

```bash
ln -s ~/.claude/skills/ram/ram ~/.local/bin/ram
```

## Ajustes

Variáveis de ambiente, em MB (a espera em segundos):

| Variável | Padrão | O que é |
|---|---|---|
| `RAM_RESERVA` | 1500 | o que fica livre para o desktop |
| `RAM_PESADA` | 2000 | a partir daqui a tarefa entra na fila |
| `RAM_PADRAO` | 6000 | estimativa de rótulo nunca medido |
| `RAM_ESPERA` | 1800 | segundos esperando memória antes de desistir (saída 75) |

O teto de cada tarefa é a memória total menos 3000 MB.
