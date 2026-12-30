# Lista de comandos do Lab-SOC — Marcelo

Comandos digitados no laboratório, do primeiro ao último, com o que cada um faz.

## Atalhos do teclado

- **Ctrl + Alt + T** — abre o terminal no Lubuntu.
- **q** — sai da tela de logs e volta para a linha de comando.
- **Ctrl + C** — cancela um comando digitado errado, sem estragar nada.

## Comandos, na ordem

1. `whoami`
   Mostra o nome do usuário logado no terminal. No laboratório respondeu **euriston**.

2. `ip a`
   Mostra os endereços IP e as placas de rede da máquina. No laboratório mostrou o IP interno da máquina virtual, **10.0.2.15**.

3. `ss -tuln`
   Mostra as **portas abertas** esperando conexão. Serve para descobrir se algum serviço está exposto sem você saber. No laboratório não havia porta estranha aberta, nem a 3389 (acesso remoto).

4. `journalctl -n 20`
   Abre o **diário do sistema** (os logs) mostrando só as **últimas 20 linhas**. Atenção: é *journal* com **u** depois do *jo*.

5. `journalctl -g DENIED --no-pager -n 5`
   Procura no diário só as linhas com a palavra **DENIED** (negado), mostra as linhas **inteiras** (`--no-pager`, sem cortar na tela) e só as **últimas 5** (`-n 5`).

6. `journalctl -p 3 -n 20 --no-pager`
   Filtra o diário por **prioridade**: o `-p 3` mostra só **erros e coisas mais graves**, as últimas 20 linhas, inteiras.

7. `last -n 5`
   Mostraria o **histórico das últimas 5 entradas** no sistema, mas esse comando **não vem instalado** nesta versão do Lubuntu. A mensagem sugeriu instalar o pacote `wtmpdb`.

8. `who`
   Mostra **quem está logado agora**. No laboratório mostrou só o usuário local (número 1000), desde as 10:52, na tela do próprio computador — nenhum estranho, nenhum IP de fora.

9. `journalctl -g Failed --no-pager -n 10`
   Procura as últimas 10 linhas com a palavra **Failed** (falhou), onde aparecem tentativas de login com senha errada. No laboratório só apareceram serviços do sistema falhando — nenhuma tentativa de login.

## Palavras para procurar nos logs

- **DENIED** = negado (o guarda de segurança bloqueou)
- **failed** = falhou
- **error** = erro
- **successfully** = com sucesso (normal)
- **Finished** = terminou (normal)
- **Connection refused** = conexão recusada

## Regra de triagem SOC

- 1 vez, programa conhecido, nada estranho depois → registra e monitora.
- Repete muitas vezes, IP desconhecido, horário estranho, ou sucesso depois das falhas → avisa na hora (escala para o N2 ou responsável).
- Mesma hora + mesmo número de registro = mesmo evento, não conta duas vezes.
