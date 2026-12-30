# Estudos SOC — Marcelo Souza de Jesus

Repositório de estudos práticos de **cibersegurança defensiva (SOC)**, feitos em laboratório próprio.

Sou estudante de Análise e Desenvolvimento de Sistemas (Gran Faculdade) e do programa Hackers do Bem, em transição para a área de tecnologia, com foco em **Analista SOC Júnior**.

## Meu laboratório

- Notebook com Windows + **VirtualBox**
- Máquina virtual **Lab-SOC** com **Lubuntu** (Linux)
- Snapshot limpo para voltar ao estado inicial quando preciso

## O que já pratiquei

### Redes
- Classes de IP (A, B, C) e faixas privadas x públicas
- CIDR e máscaras de rede (/24, /25, /27, /22)
- Endereço de rede, broadcast e hosts utilizáveis
- Portas e serviços: 80 HTTP, 443 HTTPS, 53 DNS, 22 SSH, 25 SMTP, 3389 RDP
- MAC address e ARP

### Linux e logs (triagem SOC)
- `ip a` — endereços IP e interfaces de rede
- `ss -tuln` — portas abertas esperando conexão
- `journalctl` — leitura e filtro dos logs do sistema
  - `journalctl -n 20` — últimas 20 linhas
  - `journalctl -g DENIED --no-pager -n 5` — só eventos negados
  - `journalctl -p 3 -n 20 --no-pager` — só erros e mais graves
  - `journalctl -g Failed --no-pager -n 10` — falhas e tentativas de login
- `who` — quem está logado agora

## Arquivos deste repositório

- [`comandos-lab-soc.md`](comandos-lab-soc.md) — lista de comandos do laboratório, com explicação de cada um
- [`modelo-relatorio-triagem.md`](modelo-relatorio-triagem.md) — modelo de relatório de triagem de logs, com exemplo real do meu laboratório

## Regra de triagem que uso

- Evento único, programa conhecido, nada estranho depois → **registra e monitora**
- Repete muitas vezes, IP desconhecido, horário estranho ou sucesso depois das falhas → **escala na hora**

---

*Repositório em construção, atualizado conforme avanço nos estudos.*
