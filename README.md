# Cardputer para Android

Aplicativo Android em Kotlin que abre `http://cardputer.local` em uma WebView em tela cheia.

## Requisitos
- Android Studio recente
- Android SDK 35
- JDK 17

## Gerar o APK
1. Extraia o ZIP.
2. Abra a pasta `CardputerAndroid` no Android Studio.
3. Aguarde o Gradle sincronizar e instalar os componentes solicitados.
4. Acesse **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. O APK de debug ficará em `app/build/outputs/apk/debug/app-debug.apk`.

## Observações
- O celular precisa estar na mesma rede Wi-Fi que o servidor.
- O endereço configurado é `http://cardputer.local`.
- Como o endereço usa HTTP local, o app permite tráfego cleartext.
- Se `cardputer.local` não resolver no Android, descubra o IP local do servidor (por exemplo, `192.168.1.50`) e altere `homeUrl` em `MainActivity.kt` para `http://IP_DO_SERVIDOR:PORTA`.
- Este pacote contém o projeto-fonte. O ambiente em que foi preparado não possui Android SDK/Gradle para compilar e validar um APK binário aqui.
