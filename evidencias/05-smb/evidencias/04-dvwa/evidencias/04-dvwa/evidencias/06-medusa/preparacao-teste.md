# Preparação do teste com Medusa

## 1. Objetivo

Preparar um teste controlado de autenticação HTTP utilizando o Medusa no ambiente DVWA.

## 2. Configuração identificada

- Ferramenta: Medusa 2.3
- Módulo: web-form 2.1
- Alvo: Metasploitable 2
- Endereço: 192.168.56.102
- Formulário: /dvwa/vulnerabilities/brute/
- Método HTTP: GET
- Campos: username e password
- Mensagem de falha: Username and/or password incorrect.

## 3. Verificações realizadas

Foi confirmada a instalação do módulo web-form e identificados os parâmetros CUSTOM-HEADER, FORM-DATA e DENY-SIGNAL.

Também foi estabelecida uma sessão autenticada pelo Kali e confirmada a resposta da aplicação diante de uma credencial inválida.

## 4. Situação

A preparação técnica foi concluída. A execução automatizada com Medusa permanece pendente de validação da manutenção da sessão HTTP e da interpretação das respostas da aplicação.
