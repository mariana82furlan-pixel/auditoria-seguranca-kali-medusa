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

### 5.1 Reconhecimento da máquina de destino

Foi realizada a identificação dos serviços disponíveis no Metasploitable 2 por meio do Nmap.

Comando utilizado:

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.102
```

O objetivo foi identificar os serviços e suas respectivas versões para orientar as etapas seguintes da auditoria.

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

### 5.4 Testes de autenticação com Medusa

A ferramenta Medusa foi utilizada para explorar, em ambiente controlado, os mecanismos de autenticação dos serviços disponíveis.

Foram preparados arquivos de usuários e senhas para os testes.

Os resultados e a validação das tentativas de autenticação serão documentados conforme a conclusão dos experimentos.

### 5.5 Testes complementares

Outros cenários previstos no desafio incluem a avaliação de mecanismos de autenticação FTP e formulários web utilizando o DVWA.

Esses cenários poderão ser incorporados à documentação conforme a execução dos testes.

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

O projeto também reforçou a importância de documentar evidências, interpretar resultados e propor medidas preventivas para fortalecer a segurança da informação.

## 9. Aviso de utilização

Este projeto possui finalidade exclusivamente educacional. Todos os testes foram planejados para um ambiente virtual controlado, com sistemas disponibilizados intencionalmente para práticas de segurança da informação.

Não utilize as técnicas apresentadas em sistemas ou redes sem autorização expressa.
