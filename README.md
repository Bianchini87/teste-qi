
4. Obter chave da API da Anthropic (Claude)
Acesse https://console.anthropic.com/
Vá em API Keys > Create Key
Copie a chave (começa com `sk-ant-...`)
5. Configurar o SendGrid (e-mail grátis até 100/dia)
Acesse https://sendgrid.com e crie conta grátis
Vá em Settings > API Keys > Create API Key
Nome: `teste-qi`
Permissão: Full Access
Copie a chave (começa com `SG.`)
Vá em Settings > Sender Authentication > Single Sender Verification
Cadastre o e-mail que vai enviar os resultados (ex: `resultado@gmail.com`)
Confirme no e-mail recebido
6. Adicionar variáveis de ambiente na Vercel
No painel da Vercel, abra seu projeto
Vá em Settings > Environment Variables
Adicione as três variáveis:
Nome	Valor
`ANTHROPIC_API_KEY`	`sk-ant-sua-chave-aqui`
`SENDGRID_API_KEY`	`SG.sua-chave-aqui`
`EMAIL_REMETENTE`	`resultado@seuemail.com`
Clique em Save
Vá em Deployments e clique em Redeploy para aplicar
7. Pronto! ✅
Seu teste está 100% funcional. Acesse a URL fornecida pela Vercel (ex: `https://teste-qi.vercel.app`).
---
Fluxo completo
```
Usuário faz o teste (25 questões)
        ↓
Tela de pagamento Pix — QR Code + Chave Pix
        ↓
Usuário preenche nome + e-mail + confirma pagamento
        ↓
API /api/enviar-resultado
  ├── Claude gera relatório personalizado (HTML)
  └── SendGrid envia o e-mail para o cliente
        ↓
Tela de sucesso
```
---
Dúvidas frequentes
O e-mail está indo para spam?
Configure o SPF/DKIM no SendGrid (Sender Authentication > Domain Authentication) usando seu domínio próprio.
Como testar localmente?
Instale a Vercel CLI: `npm i -g vercel`
Copie `.env.example` para `.env.local` e preencha as chaves
Execute: `vercel dev`
Posso usar meu domínio próprio?
Sim! Na Vercel, vá em Settings > Domains e adicione seu domínio.
