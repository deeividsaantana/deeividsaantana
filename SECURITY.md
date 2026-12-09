# Política de Segurança (Security Policy)

## Reporte Responsável de Vulnerabilidades

A segurança da informação, a proteção de credenciais e o isolamento de dados operacionais são prioridades em todos os projetos mantidos por **Deivid Santana** (`@deeividsaantana`).

Caso identifique qualquer potencial vulnerabilidade de segurança, exposição indevida de configuração ou falha de cabeçalhos em algum repositório público ou aplicação publicada:

1. **Não abra uma Issue pública** contendo detalhes exploráveis da vulnerabilidade.
2. Utilize o recurso **Report a vulnerability** (Private Vulnerability Reporting) diretamente na aba **Security** deste repositório no GitHub, ou envie um relato direto para **deivid.santana7002@gmail.com** com o assunto `[SECURITY] Nome do Repositório`.
3. Inclua passos claros para reprodução, URL/arquivo afetado e impacto estimado.

## Práticas Adotadas

- **Zero segredos em código:** variáveis sensíveis jamais são versionadas; repositórios contam com *Secret Scanning* e *Push Protection* ativos.
- **Isolamento de código proprietário:** sistemas corporativos e de clientes operam em repositórios privados com controle estrito de acesso e *Row Level Security (RLS)* na camada de banco de dados.
- **Hardening Web:** aplicações públicas utilizam `Content-Security-Policy (CSP)`, `Strict-Transport-Security (HSTS)`, `X-Frame-Options`, `X-Content-Type-Options` e `Referrer-Policy`.
