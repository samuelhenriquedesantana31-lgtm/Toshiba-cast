# Toshiba Cast

Aplicativo Android baseado na versão web original do Toshiba Cast.

## Recursos
- Visualização de apresentações públicas do Canva por link.
- Conversão de páginas de PDF em imagens PNG.
- Download das imagens reunidas em um arquivo ZIP.

## Gerar o APK
O GitHub Actions gera automaticamente um APK de teste sempre que há uma alteração na branch `main), ou manualmente pela aba Actions usando o fluxo **Build Toshiba Cast APK**.

O arquivo fica disponível como artefato **Toshiba-Cast-APK** por 30 dias.

## Requisitos
- Android 7.0 ou superior (compatibilidade final depende dos recursos do dispositivo).
- Internet para carregar PDF.js, JSZip e conteúdo do Canva.

O APK inicial é uma compilação debug para instalação e testes, não uma versão assinada para publicação na Play Store.