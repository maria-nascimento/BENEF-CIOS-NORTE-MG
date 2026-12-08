# Benefícios Norte MG

Guia interativo dos benefícios dos colaboradores da Norte MG Distribuidora.
Este pacote tem duas coisas:

1. **O site** (`index.html` + pastas `img` e `icons`), que pode ser publicado de graça no GitHub Pages e salvo na tela inicial do celular como se fosse um app.
2. **O app Android (APK)**, que o próprio GitHub monta sozinho a partir do site, sem precisar instalar nada no seu computador.

---

## Passo 1: criar o repositório

1. Entre em <https://github.com> e faça login.
2. Clique em **New** (ou no **+** do canto superior direito e depois em **New repository**).
3. Nome sugerido: `beneficios-norte-mg`.
4. Marque **Public**, que é necessário para o GitHub Pages gratuito.
5. Clique em **Create repository**.

## Passo 2: enviar os arquivos

1. No repositório novo, clique em **uploading an existing file** (ou **Add file → Upload files**).
2. Descompacte o arquivo .zip no seu computador e **arraste para a página todo o conteúdo da pasta** (`index.html`, `manifest.webmanifest`, `sw.js`, `LEIA-ME.md` e as pastas `img`, `icons` e `android`).
3. Clique em **Commit changes**.

> **Atenção:** a pasta `.github` começa com ponto e fica **oculta** no Windows e no Mac, então ela pode não ir junto ao arrastar. Por isso o passo 4 cria esse arquivo direto no site do GitHub.

## Passo 3: publicar o site (GitHub Pages)

1. No repositório, vá em **Settings → Pages**.
2. Em **Branch**, escolha `main` e a pasta `/ (root)`, depois clique em **Save**.
3. Em 1 ou 2 minutos aparece o endereço, algo como
   `https://SEU-USUARIO.github.io/beneficios-norte-mg/`
4. Esse é o link para mandar aos colaboradores.

**Para salvar como app no celular:**
- **Android (Chrome):** abrir o link → **⋮** → **Adicionar à tela inicial** (ou **Instalar app**).
- **iPhone (Safari):** abrir o link → **Compartilhar** → **Adicionar à Tela de Início**.

## Passo 4: gerar o APK (opcional)

1. No repositório, clique em **Add file → Create new file**.
2. No nome do arquivo, digite exatamente: `.github/workflows/gerar-apk.yml`
3. Abra o arquivo `gerar-apk.yml` que está dentro da pasta `.github/workflows` deste pacote, copie todo o conteúdo e cole na página.
4. Clique em **Commit changes**.
5. Vá na aba **Actions**. Vai aparecer a tarefa **Gerar APK** rodando (leva uns 3 a 5 minutos).
6. Quando ficar verde ✅, clique nela e, lá embaixo em **Artifacts**, baixe **Beneficios-Norte-MG-apk**. Dentro do .zip está o `app-debug.apk`.

**Sobre o APK:**
- Funciona só em Android. Para iPhone, use o link do passo 3.
- Para instalar, o celular pede para permitir **"instalar apps desta fonte"** (fontes desconhecidas). Isso é normal para apps que não vêm da Play Store.
- O conteúdo fica dentro do app. Se mudar algum benefício, edite o `index.html` no GitHub: o APK é gerado de novo sozinho e você envia o novo arquivo para o pessoal.
- Se a tarefa ficar vermelha ❌ na aba Actions, clique nela, copie a mensagem de erro e mande para o Claude corrigir.

## Como atualizar informações

Edite o arquivo `index.html` direto no GitHub (clique no arquivo → ícone de lápis ✏️ → **Commit changes**).
O site atualiza sozinho em 1 a 2 minutos.

Dúvidas sobre benefícios: RH (38) 99988-3640.
