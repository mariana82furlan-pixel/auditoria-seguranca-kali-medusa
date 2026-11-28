# auditoria-seguranca-kali-medusa
Projeto prático de auditoria de segurança utilizando Kali Linux, Medusa e Metasploitable 2.
# Auditoria de Segurança com Kali Linux e Medusa

## 1. Apresentação

Este projeto foi desenvolvido como parte de um desafio prático da Digital Innovation One (DIO), com o objetivo de aplicar conceitos de segurança da informação, reconhecimento de vulnerabilidades e auditoria de serviços de rede.

A atividade utiliza o Kali Linux como sistema operacional de auditoria e o Metasploitable 2 como ambiente intencionalmente vulnerável, permitindo a realização de testes controlados de segurança.

O foco é compreender como configurações inadequadas de autenticação e permissões podem expor serviços e informações, além de identificar medidas para prevenir esses riscos.

## 2. Objetivos

- Compreender o funcionamento de ataques de força bruta e password spraying.
- Utilizar ferramentas de auditoria disponíveis no Kali Linux.
- Identificar usuários, serviços e compartilhamentos de rede.
- Investigar falhas de autenticação e permissões inadequadas.
- Documentar evidências técnicas e propor medidas de mitigação.

## 3. Ambiente utilizado

| Componente | Descrição |
|---|---|
| Sistema de auditoria | Kali Linux |
| Sistema de destino | Metasploitable 2 |
| Virtualização | Oracle VirtualBox |
| Rede | Host-Only |
| IP do alvo | 192.168.56.102 |
| Ferramentas | Nmap, Medusa, enum4linux e smbclient |

Os testes foram realizados em ambiente virtual isolado, utilizando uma máquina propositalmente vulnerável para fins educacionais.

## 4. Ferramentas utilizadas

**Nmap:** identificação de portas abertas, serviços e versões.

**Medusa:** ferramenta de auditoria utilizada para testar a segurança de mecanismos de autenticação.

**enum4linux:** enumeração de informações disponibilizadas pelo serviço SMB.

**smbclient:** acesso e investigação de compartilhamentos de arquivos SMB.

## 5. Procedimentos e resultados

### 5.1 Reconhecimento de portas e serviços com Nmap

Foi realizada uma varredura direcionada ao Metasploitable 2 utilizando o Nmap, com o objetivo de identificar portas e serviços disponíveis no ambiente de testes.

**Comando executado:**

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.102
```

A análise contemplou as portas associadas aos serviços FTP (21), SSH (22), HTTP (80) e SMB (445 e 139). A opção `-sV` foi utilizada para identificar as versões dos serviços detectados.

O reconhecimento forneceu informações iniciais sobre a superfície de exposição do alvo, orientando as etapas seguintes da auditoria, especialmente as análises dos serviços de rede e compartilhamento de arquivos.

O registro da atividade está disponível em `evidencias/02-reconhecimento/resultado-nmap.md`.
### 5.2 Enumeração SMB

Foi utilizada a ferramenta enum4linux para identificar informações disponibilizadas pelo serviço SMB.

Comando:

```bash
enum4linux -a 192.168.56.102 | tee enum4_output.txt
```

**Resultados identificados:**

- Servidor Samba 3.0.20-Debian.
- Grupo de trabalho WORKGROUP.
- Possibilidade de estabelecer sessão anônima.
- Identificação de 34 contas de usuários e serviços.
- Identificação de cinco compartilhamentos SMB.

### 5.3 Investigação do compartilhamento SMB

Durante a enumeração, o compartilhamento `tmp` apresentou acesso permitido sem autenticação.

Comando utilizado:

```bash
smbclient //192.168.56.102/tmp -N
```

Foi possível listar os arquivos disponíveis por meio do comando:

```text
ls
```

Posteriormente, foi realizado um teste controlado de escrita, utilizando um arquivo de teste.

```text
put teste_smb.txt
```

**Resultado:** o servidor aceitou o envio do arquivo sem exigir credenciais.

Após a confirmação, o arquivo foi removido:

```text
del teste_smb.txt
```

A listagem posterior confirmou sua exclusão.

**Conclusão:** foi identificada uma configuração inadequada de permissões no compartilhamento SMB, permitindo acesso anônimo para leitura e escrita.

### 5.4 Preparação dos testes de autenticação com Medusa

Foi realizada a preparação da ferramenta Medusa, versão 2.3, para avaliar mecanismos de autenticação em ambiente controlado.

Foram criados arquivos de usuários e senhas para utilização nos testes, além de identificadas as opções disponíveis no módulo `web-form`, versão 2.1.

Durante a investigação do DVWA, foi identificado um formulário de autenticação que utiliza o método HTTP GET, com os campos `username` e `password`.

Também foi identificada a mensagem retornada pela aplicação diante de uma tentativa inválida: "Username and/or password incorrect."

Embora a configuração do ambiente e a preparação dos parâmetros tenham sido realizadas, a execução automatizada com Medusa não foi validada até o momento.

### 5.5 Análise complementar com DVWA

Foi utilizada a aplicação Damn Vulnerable Web Application (DVWA), instalada no ambiente Metasploitable 2, para investigar o comportamento de um formulário de autenticação.

A análise foi realizada com o nível de segurança configurado como Low no navegador.

Por meio das ferramentas de desenvolvedor do navegador e de requisições realizadas com curl, foram identificados os parâmetros do formulário, o método HTTP utilizado e a resposta apresentada pela aplicação diante de credenciais inválidas.

Essa etapa permitiu compreender a estrutura de um formulário web vulnerável e preparar sua avaliação por meio de ferramentas de auditoria.

## 6. Análise dos riscos identificados

A investigação do compartilhamento SMB demonstrou que permissões excessivas podem comprometer a segurança de um servidor.

O acesso anônimo de escrita permite que usuários não autenticados depositem arquivos no ambiente, representando risco à integridade dos dados e podendo facilitar outras ações indevidas, dependendo das permissões e da utilização posterior desses arquivos.

## 7. Recomendações de mitigação

- Desabilitar o acesso anônimo aos compartilhamentos SMB.
- Restringir permissões de leitura e escrita conforme a necessidade de cada usuário.
- Utilizar autenticação forte e senhas individuais.
- Monitorar tentativas de autenticação malsucedidas.
- Implementar políticas de bloqueio temporário após sucessivas tentativas inválidas.
- Manter sistemas e serviços atualizados.
- Restringir o acesso aos serviços de rede por meio de regras de firewall.
- Realizar auditorias periódicas das permissões e configurações dos serviços.

## 8. Considerações finais

A atividade permitiu compreender, na prática, a importância da identificação de serviços, da enumeração de informações e da análise de permissões em ambientes de rede.

Os testes realizados demonstraram como configurações inadequadas de compartilhamento podem permitir acesso não autenticado a recursos do servidor.

A utilização das ferramentas Nmap, enum4linux e smbclient contribuiu para o desenvolvimento de habilidades práticas em auditoria de segurança. A utilização do Medusa complementa o estudo dos mecanismos de autenticação e dos riscos relacionados a ataques de força bruta.

O projeto também reforçou a importância de documentar evidências, interpretar resultados e propor medidas preventivas para fortalecer a segurança da informação. A preparação do Medusa e a análise do formulário DVWA permitiram aprofundar o estudo dos mecanismos de autenticação e dos riscos associados a tentativas automatizadas de acesso, evidenciando também a importância da validação técnica dos resultados obtidos.

## 9. Aviso de utilização

Este projeto possui finalidade exclusivamente educacional. Todos os testes foram planejados para um ambiente virtual controlado, com sistemas disponibilizados intencionalmente para práticas de segurança da informação.

Não utilize as técnicas apresentadas em sistemas ou redes sem autorização expressa.
