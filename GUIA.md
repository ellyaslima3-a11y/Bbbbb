# COMUNICAÇÃO — Guia rápido (Convite + Deploy + PWA)

## 1) Criar o Firebase (do zero)
1. Crie um projeto no Firebase.
2. **Authentication → Sign-in method**: habilite **Email/Password**.
3. **Firestore Database**: crie o banco em **Multi-region** (recomendado para acesso mundial).  
   - Sugestão: escolha a multi-região mais próxima do seu público (ex.: Américas).

## 2) Variáveis de ambiente
Copie `.env.example` para `.env.local` e preencha:
- `NEXT_PUBLIC_FIREBASE_*` (config do app web)
- `FIREBASE_SERVICE_ACCOUNT` (JSON do service account, em 1 linha)
- `BOOTSTRAP_INVITE_TOKEN` (token forte, usado **uma única vez** para criar o primeiro Admin)

## 3) Criar o primeiro Admin (somente por convite)
1. Suba o site (local ou deploy) com `BOOTSTRAP_INVITE_TOKEN` configurado.
2. Abra:
   - `/convite?token=SEU_BOOTSTRAP_INVITE_TOKEN`
3. Crie a conta (email + senha).  
   Pronto: esta conta vira **Admin** automaticamente, e o token é marcado como “usado”.

> Dica: após criar o primeiro Admin, você pode **remover** `BOOTSTRAP_INVITE_TOKEN` do ambiente para reforçar a segurança.

## 4) Convidar novos usuários (Membros)
1. Entre com a conta Admin.
2. Acesse:
   - `/admin/convites`
3. Clique em “Gerar novo convite” e envie o link para a pessoa.

## 5) Deploy global (Vercel)
1. Suba o projeto em um repositório (GitHub/GitLab).
2. Importe na Vercel e configure as variáveis:
   - `NEXT_PUBLIC_FIREBASE_*`
   - `FIREBASE_SERVICE_ACCOUNT`
   - `BOOTSTRAP_INVITE_TOKEN` (apenas até criar o primeiro Admin)
3. Deploy. A Vercel já entrega via **CDN global** (rápido no mundo todo).

## 6) PWA (instalável)
- Android (Chrome): menu → **Adicionar à tela inicial**
- Desktop (Chrome/Edge): ícone de instalação na barra de endereços

## 7) APK (Android) — Capacitor (web empacotado)
Este projeto já inclui a pasta `android/` (Capacitor).  
Ele abre o **site em produção** dentro do app (WebView).

1. Faça o deploy na Vercel e pegue sua URL (ou domínio).
2. Edite `capacitor.config.ts` e troque:
   - `server.url` → sua URL real
3. No seu computador (com Android Studio instalado):
   - `npm install`
   - `npx cap sync android`
   - `cd android && ./gradlew assembleDebug`
4. O APK debug costuma sair em:
   - `android/app/build/outputs/apk/debug/app-debug.apk`
