# Reconhecimento de alvo

Primeira etapa de um pentest: descobrir se o alvo está ativo e quais serviços ele expõe.

## 1. Testar conectividade — `ping`

Envia um pacote **ICMP echo request** para o alvo. Se ele responder (*echo reply*), está ativo e alcançável.

```bash
ping -c 4 IP_DO_ALVO
```

- `-c 4`: envia apenas 4 pacotes (em vez de ficar enviando infinitamente).
- Algumas máquinas bloqueiam ICMP por configuração, então a ausência de resposta não significa necessariamente que o host está desligado.

## 2. Descobrir portas abertas — `nmap`

Ferramenta mais usada para escanear portas e identificar serviços rodando num alvo.

```bash
sudo nmap -sV IP_DO_ALVO
```

- `-sV`: tenta identificar a versão do serviço rodando em cada porta aberta.
- `-p 21`: escaneia só uma porta específica (ex: FTP).
- `-sn 10.10.10.0/24`: varre uma sub-rede inteira procurando hosts ativos, sem escanear portas.

### Exemplo de saída

```
21/tcp  open  ftp     vsftpd 3.0.3
23/tcp  open  telnet
```

Cada porta aberta é um possível ponto de entrada. O próximo passo é investigar o serviço rodando em cada uma.

## 3. Identificar o sistema operacional

O próprio `nmap -sV` ou um scan com `-O` costuma indicar se o alvo roda Unix/Linux ou Windows, o que muda as técnicas de exploração usadas depois.
