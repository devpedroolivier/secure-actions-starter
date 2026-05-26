# secure-actions-starter

CI/CD permissivo aumenta o impacto de uma dependência ou action comprometida.
Um workflow com token amplo pode escrever no repositório, publicar pacotes ou acessar dados além do necessário.
A solução deste projeto é declarar `permissions` explicitamente e conceder só `contents: read`.
O workflow roda um teste Python mínimo a cada push ou pull request.
Assim, a automação valida o código sem receber permissões de escrita por padrão.
O aprendizado foi tratar permissões de pipeline como parte da segurança de supply chain.


