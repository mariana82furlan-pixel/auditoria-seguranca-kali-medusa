# Teste de acesso anônimo ao compartilhamento SMB

## 1. Objetivo

Verificar se o compartilhamento SMB `tmp`, disponibilizado pelo servidor Metasploitable 2, permite acesso sem autenticação.

## 2. Comando utilizado

```bash
smbclient //192.168.56.102/tmp -N
```

O parâmetro `-N` permite tentar a conexão sem informar uma senha.

## 3. Resultado observado

A conexão foi estabelecida com sucesso, sem solicitação de credenciais.

Após o acesso, foi executado o comando:

```bash
ls
```

A listagem apresentou os seguintes itens:

- `.ICE-unix`
- `4477.jsvc_up`
- `.X11-unix`
- `.X0-lock`

## 4. Análise

O teste confirmou que o compartilhamento `tmp` permite acesso anônimo e visualização de seu conteúdo. Essa configuração pode representar um risco, pois usuários não autenticados conseguem acessar informações disponibilizadas nesse compartilhamento.

## 5. Recomendações

- Restringir o acesso anônimo aos compartilhamentos SMB.
- Conceder permissões somente aos usuários que necessitam do serviço.
- Revisar periodicamente as permissões configuradas.
- Monitorar conexões e atividades nos compartilhamentos.

## 6. Conclusão

O teste demonstrou que o compartilhamento `tmp` aceita conexões sem autenticação. O resultado reforça a necessidade de controlar o acesso aos recursos de rede e evitar permissões excessivamente abertas.

**Ambiente:** laboratório virtual isolado com Kali Linux e Metasploitable 2.
