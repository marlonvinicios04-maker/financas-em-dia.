# Minhas Dívidas (Android)

Projeto Android do app Minhas Dívidas. O app funciona sem internet e guarda as dívidas no próprio celular.

## Opção 1: gerar o APK pelo GitHub (sem instalar nada)

1. Crie uma conta em github.com (se ainda não tiver) e crie um repositório novo, por exemplo `minhas-dividas`.
2. Na página do repositório, toque em **Add file → Upload files** e envie **todo o conteúdo desta pasta**, incluindo a pasta `.github`.
   Pelo navegador do computador é mais fácil: arraste as pastas para a página.
3. Abra a aba **Actions**. O processo "Gerar APK" começa sozinho e leva uns 3 a 5 minutos.
4. Quando ficar verde, abra o processo e baixe **MinhasDividas-apk** em *Artifacts*. Dentro do .zip está o `MinhasDividas.apk`.

## Opção 2: Android Studio

1. Abra esta pasta no Android Studio (File → Open).
2. Aguarde a sincronização e use **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.
3. O APK fica em `app/build/outputs/apk/debug/app-debug.apk`.

## Instalar no celular

Envie o APK para o celular, abra o arquivo e permita "instalar apps desconhecidos" quando o Android pedir.

## Passar os dados da versão web para o app

Na versão web, toque em **Copiar backup**. No app, toque em **Restaurar backup** e cole o texto.
