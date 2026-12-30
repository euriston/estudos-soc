# Modelo de relatório de triagem SOC — Marcelo

Use quando encontrar DENIED, failed ou error num log. Não copie a linha inteira: resuma nestes 6 pontos.

## Modelo em branco (copiar e preencher)

- **Quando:** data e hora do evento
- **Onde:** nome da máquina / sistema
- **O que aconteceu:** quem foi negado/falhou e o que tentou fazer
- **Quantas vezes:** conferir hora e número do registro (mesma hora + mesmo número = mesmo evento, não conta duas vezes)
- **Minha avaliação:** normal do sistema / suspeito — e por quê
- **O que eu fiz:** registrei e monitorei / escalei para o N2 ou responsável

Regra de decisão:
- 1 vez, programa conhecido, nada estranho depois → registra e monitora.
- Repete muitas vezes, IP desconhecido, horário estranho, ou sucesso depois das falhas → avisa na hora (escala).

## Exemplo real — seu laboratório, 27/12/2026

- **Quando:** 27/12/2026, 10:59:10
- **Onde:** marcelo-virtualbox (Lab-SOC, Lubuntu)
- **O que aconteceu:** AppArmor negou (DENIED) ao programa systemd-detect-virt a permissão perfmon; também houve negações ao fusermount3 (setuid e dac_override) às 10:52.
- **Quantas vezes:** 5 linhas DENIED no total, de programas do próprio sistema. A linha das 10:59:10 apareceu 2 vezes na tela, mas era o mesmo evento (mesma hora, mesmo número de registro audit ...:224).
- **Minha avaliação:** normal — são programas do sistema pedindo permissão fora do permitido; o guarda (AppArmor) bloqueou e o sistema seguiu funcionando. Sem sinal de invasor.
- **O que eu fiz:** registrei e monitorei; não precisou escalar.

Comandos que você usou:
- `journalctl -n 20` — últimas 20 linhas do diário do sistema
- `journalctl -g DENIED --no-pager -n 5` — só as linhas com DENIED, inteiras, últimas 5
- Próximo passo combinado: `journalctl -p 3 -n 20` — filtrar só os erros

## Frase pronta pra entrevista

"No meu laboratório com Linux em máquina virtual, eu leio os logs do sistema com journalctl, filtro eventos como DENIED, confiro se é duplicado pela hora e pelo número do registro, avalio se é comportamento normal do sistema ou sinal de ataque e registro a triagem antes de escalar."
