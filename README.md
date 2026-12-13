# HEXNODE — projeto Android

Projeto refeito do zero: aplicativo Android com WebView, tela principal direta, seletor nativo de arquivos e biblioteca local.

## Recursos
- Importação de arquivos `.html`, `.htm` e `.zip`.
- Biblioteca persistente via IndexedDB.
- Execução HTML dentro do app.
- Seletor Android implementado por `WebChromeClient.onShowFileChooser`.
- ZIP: procura automaticamente index.html, main.html ou game.html (ou o HTML mais curto). Referências relativas comuns a imagens, scripts, estilos e áudio são convertidas para data URLs.

## Compilar
Abra a pasta no Android Studio (ou use Gradle 8.9 e Android SDK):
`gradle assembleDebug`

APK debug: `app/build/outputs/apk/debug/app-debug.apk`

## Limitações conhecidas
- O leitor ZIP JSZip é carregado de CDN; a primeira importação ZIP precisa de internet.
- Projetos HTML muito complexos podem depender de APIs/servidores externos, caminhos especiais, módulos ES, workers ou recursos que um único HTML empacotado não consegue reproduzir perfeitamente.
- O pacote entregue é o código-fonte Android, não um APK já compilado/testado em aparelho físico.
