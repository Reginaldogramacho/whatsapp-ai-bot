# 🚀 Deploy no Render.com — Passo a Passo

## O que você vai precisar (tudo grátis)
- Conta no GitHub: https://github.com
- Conta no Render: https://render.com
- Chave Groq (IA gratuita): https://console.groq.com

---

## ETAPA 1 — Subir o código no GitHub

### 1.1 Instale o Git
Baixe em: https://git-scm.com/downloads

### 1.2 Crie um repositório no GitHub
1. Acesse https://github.com/new
2. Nome: `whatsapp-ai-bot`
3. Deixe **Privado** (recomendado)
4. Clique em **"Create repository"**

### 1.3 Envie os arquivos
Abra o terminal na pasta do projeto e execute:

```bash
git init
git add .
git commit -m "primeiro commit"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/whatsapp-ai-bot.git
git push -u origin main
```
> Substitua SEU_USUARIO pelo seu usuário do GitHub

---

## ETAPA 2 — Criar o serviço no Render

1. Acesse https://render.com e faça login
2. Clique em **"New +"** → **"Web Service"**
3. Conecte sua conta GitHub (autorize o Render)
4. Selecione o repositório `whatsapp-ai-bot`
5. Configure assim:

| Campo | Valor |
|-------|-------|
| Name | whatsapp-ai-bot |
| Region | Frankfurt (EU) ou Ohio (US) |
| Branch | main |
| Runtime | Node |
| Build Command | `npm install` |
| Start Command | `npm start` |
| Plan | **Free** |

6. Clique em **"Create Web Service"**

---

## ETAPA 3 — Adicionar a chave Groq

1. Ainda no Render, vá em **Environment** (menu lateral)
2. Clique em **"Add Environment Variable"**
3. Adicione:
   - Key: `GROQ_API_KEY`
   - Value: sua chave do Groq (obtida em https://console.groq.com)
4. Clique em **"Save Changes"**

### Como obter a chave Groq gratuita:
1. Acesse https://console.groq.com
2. Faça login com Google
3. Clique em **"API Keys"** no menu
4. Clique em **"Create API Key"**
5. Copie a chave gerada (começa com `gsk_...`)

---

## ETAPA 4 — Acessar o painel

Após o deploy (~3-5 minutos), o Render vai gerar uma URL como:
`https://whatsapp-ai-bot.onrender.com`

Acesse essa URL no navegador — seu painel estará lá!

---

## ETAPA 5 — Conectar o WhatsApp

1. No painel, clique em **Conectar**
2. Clique em **"Conectar WhatsApp"**
3. Escaneie o QR Code com seu celular
4. Pronto! O bot está ativo 24h na nuvem ✅

---

## ⚠️ Sobre o plano gratuito do Render

O plano free "dorme" após 15 minutos sem visitas.
O projeto já inclui um **keep-alive automático** (ping a cada 14 min) para evitar isso.

Se mesmo assim dormir, a primeira mensagem do cliente pode demorar ~30 segundos para ser respondida enquanto o serviço acorda.

**Para evitar totalmente:** considere o plano Starter ($7/mês no Render).

---

## 🔄 Atualizar o bot depois

Quando quiser alterar o código, basta:
```bash
git add .
git commit -m "atualização"
git push
```
O Render faz o redeploy automaticamente!

---

## ❓ Problemas comuns

**Build falhou**
→ Verifique se o `package.json` está correto

**QR Code não aparece**
→ Aguarde 2-3 minutos após o deploy para o Puppeteer instalar

**Bot não responde**
→ Verifique se `GROQ_API_KEY` está configurada em Environment

**Serviço dormindo**
→ O keep-alive interno resolve. Se persistir, visite a URL manualmente.

---

*Bot gratuito: Groq AI + Render.com + WhatsApp Web.js*
