# FTP (File Transfer Protocol)

## O que é

Protocolo para transferência de arquivos entre máquinas, rodando por padrão na **porta 21/tcp**.

## Login anônimo

Muitos servidores FTP permitem acesso público, sem conta própria, usando o usuário especial:

```
Name: anonymous
Password: (qualquer coisa, ou Enter)
```

Isso só funciona se o administrador do servidor tiver habilitado essa opção — não é possível logar com qualquer usuário real sem saber a senha correta dele.

## Comandos básicos dentro da sessão FTP

| Comando | Função |
|---|---|
| `ls` ou `dir` | Lista arquivos e pastas disponíveis |
| `get nome_arquivo` | Baixa um arquivo do servidor para a sua máquina |
| `put nome_arquivo` | Envia um arquivo da sua máquina para o servidor |
| `ftp -?` | Mostra o menu de ajuda do cliente FTP |

## Códigos de resposta

O FTP responde com códigos numéricos de 3 dígitos:

| Faixa | Significado |
|---|---|
| `2xx` | Sucesso (ex: `230` = login bem-sucedido) |
| `3xx` | Precisa de mais uma etapa (ex: usuário aceito, aguardando senha) |
| `4xx` / `5xx` | Erro |

## Exemplo de uso completo

```bash
ftp IP_DO_ALVO
Name: anonymous
Password: [Enter]
ftp> ls
ftp> get arquivo_encontrado.txt
ftp> exit
```
