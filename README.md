
name: Gerar APK VendaFacil

on:
  workflow_dispatch:
  push:
    paths:
      - 'VendaFacil-Projeto-Android.zip'
      - '.github/workflows/build-apk.yml'

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Extrair projeto
        run: |
          mkdir source
          unzip -o VendaFacil-Projeto-Android.zip -d source

      - name: Compilar APK
        run: gradle -p source assembleDebug

      - name: Disponibilizar APK
        uses: actions/upload-artifact@v4
        with:
          name: VendaFacil-APK
          path: source/app/build/outputs/apk/debug/app-debug.apk
          
