# Análise do formulário Brute Force – DVWA

## 1. Objetivo

Identificar as características do formulário Brute Force do DVWA para preparar um teste controlado de autenticação com o Medusa.

## 2. Ambiente

- Sistema de testes: Kali Linux
- Máquina vulnerável: Metasploitable 2
- Aplicação: DVWA 1.0.7
- Endereço: `http://192.168.56.102/dvwa/vulnerabilities/brute/`
- Nível de segurança: Low

## 3. Características identificadas

| Característica | Resultado |
|---|---|
| Método HTTP | GET |
| Campo de usuário | username |
| Campo de senha | password |
| Botão de envio | Login |
| Mensagem de falha | Username and/or password incorrect. |
| Cookies identificados | PHPSESSID e security |

## 4. Procedimento

A inspeção foi realizada pelo navegador, utilizando as ferramentas de desenvolvedor (DevTools), nas abas Network e Headers.

Foi realizada uma tentativa manual com credenciais incorretas para identificar a mensagem de falha retornada pela aplicação.

## 5. Resultado

Foi possível identificar os parâmetros enviados pelo formulário, o método HTTP utilizado e a mensagem apresentada quando a autenticação falha.

Essas informações serão utilizadas na configuração do teste controlado com o Medusa.

**Observação:** os valores dos cookies de sessão não foram registrados neste documento por segurança.
