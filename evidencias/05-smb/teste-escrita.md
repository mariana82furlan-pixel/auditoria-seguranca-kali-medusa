# Teste de escrita e exclusão no compartilhamento SMB

## 1. Objetivo

Verificar se o compartilhamento SMB `tmp` permite que um usuário conectado anonimamente envie e exclua arquivos.

## 2. Procedimentos realizados

Primeiro, foi criado um arquivo de teste local no Kali Linux:

```bash
echo "Teste de permissao SMB" > teste_smb.txt
```

Em seguida, foi estabelecida uma conexão anônima com o compartilhamento:

```bash
smbclient //192.168.56.102/tmp -N
```

Dentro do compartilhamento, foram executados os comandos:

```bash
put teste_smb.txt
```

Para enviar o arquivo ao compartilhamento, e:

```bash
del teste_smb.txt
```

Para excluir o arquivo enviado.

## 3. Resultados observados

- O envio do arquivo foi concluído com sucesso.
- A exclusão do arquivo também foi concluída com sucesso.
- Uma nova listagem do compartilhamento confirmou que o arquivo de teste não estava mais presente.

## 4. Análise

O teste demonstrou que o compartilhamento `tmp` permite não apenas acesso anônimo e leitura de conteúdo, mas também operações de escrita e exclusão de arquivos.

Essa configuração representa um risco, pois usuários sem autenticação podem modificar o conteúdo disponibilizado no compartilhamento.

## 5. Recomendações

- Desabilitar o acesso anônimo quando não for necessário.
- Restringir permissões de escrita e exclusão.
- Conceder acesso somente a usuários autorizados.
- Monitorar alterações realizadas nos compartilhamentos.

## 6. Conclusão

O teste confirmou que o compartilhamento SMB `tmp` permite operações de escrita e exclusão sem autenticação. O resultado evidencia a importância de configurar adequadamente as permissões de acesso aos recursos compartilhados.

**Ambiente:** laboratório virtual isolado com Kali Linux e Metasploitable 2.
