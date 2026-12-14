# S.J.P.P. — Portal Institucional

**Portal institucional | Projecto “Eco no Silêncio”**

Repositório do portal institucional desenvolvido para apresentar informação, conteúdos e canais de contacto de forma organizada e acessível.

## Funcionalidades do portal

- Apresentação institucional
- Eixos e conteúdos programáticos
- Notícias e actualizações
- Agenda e eventos
- Documentos públicos
- Formulário de contacto

## Tecnologias

- React
- Vite
- Supabase (PostgreSQL e conteúdos)
- Vercel (estrutura preparada para publicação)

## Desenvolvimento local

Requisitos: Node.js e npm.

```bash
git clone https://github.com/Fernandosantarosa-bit/sjpp.git
cd sjpp
npm install
cp .env.example .env.local
npm run dev
```

Configurar no ficheiro `.env.local`:

```env
VITE_SUPABASE_URL=https://SEU-PROJECTO.supabase.co
VITE_SUPABASE_ANON_KEY=SUA_CHAVE_PUBLICAVEL
```

Gerar a versão de produção:

```bash
npm run build
npm run preview
```

## Segurança

- Nunca incluir a chave `service_role` no frontend.
- Manter as políticas Row Level Security activas e adequadas às tabelas públicas.
- Guardar credenciais privadas apenas nas variáveis de ambiente do serviço de publicação.

---

Documentação técnica do projecto. Os conteúdos e dados devem ser mantidos actualizados pela equipa responsável.
