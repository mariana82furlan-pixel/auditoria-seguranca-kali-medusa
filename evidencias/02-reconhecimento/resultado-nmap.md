# Reconhecimento com Nmap

## Objetivo
Identificar portas e serviços disponíveis no Metasploitable 2.

## Comando utilizado

nmap -sV -p 21,22,80,445,139 192.168.56.102

## Resultado
Foram investigados os serviços FTP, SSH, HTTP e SMB.

## Conclusão
O reconhecimento permitiu identificar serviços
que seriam analisados nas etapas seguintes da auditoria.
