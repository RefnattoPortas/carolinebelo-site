# Site — Caroline Belo

Site institucional estático da terapeuta Caroline Belo.

- Site publicado: https://refnattoportas.github.io/carolinebelo-site/
- Painel: https://refnattoportas.github.io/carolinebelo-site/painel/

## Tecnologia

- HTML, CSS e JavaScript estáticos (GitHub Pages).
- Supabase para contatos, depoimentos e autenticação do painel.
- Workflow `.github/workflows/keep-supabase.yml` para manter o projeto Supabase ativo.

## Antes de ativar os dados

1. Criar o projeto no Supabase.
2. Executar o SQL em `Templates/supabase/16-terapia.sql` do repositório `Sites`.
3. Criar a usuária admin em Authentication > Users e cadastrar o ID em `public.admin_users`.
4. Preencher `config.js` com a URL do projeto e a chave `anon`.
5. Configurar os secrets do GitHub Actions:
   - `SUPABASE_URL`
   - `SUPABASE_ANON_KEY`
   - `SUPABASE_ACCESS_TOKEN` (opcional, para restauração automática)
   - `SUPABASE_PROJECT_REF` (opcional)

Nunca colocar a chave `service_role` neste repositório ou no `config.js`.

## Domínio próprio

Quando o domínio for registrado, adicionar o arquivo `CNAME` com o domínio e configurar o DNS no Registro.br. Atualizar também a meta `og:image` para a URL definitiva.

O guia completo está em `Templates/16-terapia-DEPLOY.md` no repositório `Sites`.
