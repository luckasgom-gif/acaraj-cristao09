# Acarajé da Edite — Gestão Segura (Supabase + RLS)

Arquivos do pacote:
- `index.html`: painel web/mobile com login real, fechamento de caixa (contado vs. esperado), filtro por período e ajuste rápido de estoque.
- `manifest.json`: permite instalar como app na tela inicial do celular.
- `setup.sql`: script para criar as tabelas com proteção RLS no Supabase.

Passos rápidos:
1. No Supabase, rode `setup.sql` no **SQL Editor**.
2. Em **Authentication**, desative o cadastro aberto (Sign ups) e crie seu usuário manualmente.
3. No `index.html`, substitua `SUPABASE_URL` e `SUPABASE_ANON_KEY` (nunca use `service_role`).
4. Suba `index.html` e `manifest.json` para seu repositório privado no GitHub e publique via **Cloudflare Pages**.
