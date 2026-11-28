# Resultado da enumeração SMB com enum4linux

## 1. Objetivo

Realizar a enumeração do serviço SMB no ambiente Metasploitable 2, identificando informações sobre o servidor Samba, possíveis contas de usuário e compartilhamentos de rede disponíveis.

## 2. Comando utilizado

```bash
enum4linux -a 192.168.56.102 | tee enum4_output.txt
```

O parâmetro `-a` solicita a execução de diferentes verificações de enumeração. O comando `tee` permite exibir o resultado no terminal e salvá-lo simultaneamente em um arquivo.

## 3. Resultados observados

Durante a execução, foram identificadas as seguintes informações:

- **Servidor:** 192.168.56.102
- **Sistema de compartilhamento:** Samba
- **Versão identificada:** Samba 3.0.20-Debian
- **Grupo de trabalho:** WORKGROUP
- **Sessão nula:** o servidor permitiu uma conexão sem informar usuário e senha.
- **Contas:** foram enumeradas 34 contas de usuário.
- **Compartilhamentos identificados:** print$, tmp, opt, IPC$ e ADMIN$.

## 4. Análise dos resultados

A identificação de uma sessão nula demonstra que o servidor permite obter determinadas informações sem autenticação prévia. A enumeração de contas e compartilhamentos também revela informações que poderiam auxiliar um agente mal-intencionado em tentativas posteriores de acesso.

Foi observado que o compartilhamento `tmp` permitiu acesso anônimo para listagem de seu conteúdo. Outros compartilhamentos apresentaram restrições de acesso durante os testes.

Esses resultados indicam uma configuração de compartilhamento que merece revisão, especialmente quanto à exposição de informações e às permissões concedidas a usuários não autenticados.

## 5. Considerações de segurança

Como medidas de proteção, recomenda-se:

- Desabilitar o acesso anônimo ou por sessão nula, quando não for necessário.
- Restringir o acesso aos compartilhamentos por usuário e grupo.
- Revisar as permissões de leitura, escrita e exclusão.
- Atualizar o Samba para uma versão com suporte e correções de segurança.
- Monitorar tentativas de conexão e acessos aos compartilhamentos.

## 6. Conclusão

A enumeração com enum4linux permitiu identificar informações relevantes sobre o serviço SMB do ambiente de laboratório, incluindo acesso por sessão nula, contas de usuário e compartilhamentos disponíveis. Os resultados demonstram a importância de configurar adequadamente os serviços de compartilhamento de arquivos e limitar a exposição de informações da infraestrutura.

**Observação:** os testes foram realizados exclusivamente no ambiente virtual de laboratório, com finalidade educacional.
