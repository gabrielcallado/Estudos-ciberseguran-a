# Telnet

## O que é

Serviço que permite acessar o terminal remoto de outra máquina. Roda por padrão na **porta 23/tcp**.

## Por que é considerado inseguro

Todo o tráfego do Telnet (incluindo usuário e senha) é transmitido **sem criptografia**, em texto puro. Qualquer pessoa capturando o tráfego da rede consegue ler login e senha. Por isso, hoje em dia ele foi substituído pelo **SSH**, que criptografa a comunicação.

## Como conectar

```bash
telnet IP_DO_ALVO
```

O serviço pede usuário e senha, igual um login normal.

## Falha comum encontrada em laboratório

Algumas máquinas mal configuradas permitem login como usuários administrativos (ex: `root`) **com a senha em branco** — basta apertar Enter no campo de senha. Isso é uma falha crítica de configuração, não uma característica do protocolo em si.

```
login: root
Password: [Enter]
```

Se o login funcionar, você ganha acesso total ao sistema como administrador.
