# Troca de Carro de Grelha - Usina 8

Este site exibe a previsão de troca de carro de grelha com monitoramento online da velocidade via PI Web API.

## Como usar

1. Clone este repositório no GitHub Pages.
2. Abra o `index.html` no navegador.
3. Preencha os seguintes campos:
   - **WebId**: O identificador do atributo de velocidade da grelha no PI System.
   - **Usuário**: Seu nome de usuário para autenticação no PI Web API.
   - **Senha**: Sua senha para autenticação.
   - **Número do carro atual** e **Número do carro da troca**.

A velocidade será atualizada automaticamente a cada 10 segundos.

## Requisitos

- Acesso ao PI Web API da Vale.
- WebId válido do atributo de velocidade.
- Credenciais de autenticação válidas.

## Segurança

Este projeto utiliza autenticação básica. Não compartilhe suas credenciais publicamente. Para produção, recomenda-se autenticação integrada ou OAuth.

## Licença

Uso interno para fins operacionais.
