# Conexão VPN para laboratórios

## O que é

Para acessar as máquinas vulneráveis dos laboratórios (HTB, THM), é preciso primeiro se conectar à rede interna deles via **VPN**. Sem isso, seu computador não enxerga o IP do alvo.

## Ferramenta usada

**OpenVPN** — serviço padrão usado pelo Hack The Box e TryHackMe para formar a conexão VPN com os labs.

## Como conectar

1. Baixe o arquivo de configuração `.ovpn` pela plataforma (botão "Connect"/"Start Machine").
2. No terminal:

```bash
sudo openvpn nome-do-arquivo.ovpn
```

3. Quando aparecer `Initialization Sequence Completed`, a VPN está ativa.
4. Deixe esse terminal aberto. Use outro terminal para interagir com o alvo.

## Observações

- Sem a VPN ativa, nenhum comando (ping, nmap, ftp, etc.) consegue alcançar a máquina do laboratório.
- O IP da sua VPN normalmente é algo como `10.10.14.x`, e o do alvo `10.10.x.x`.
