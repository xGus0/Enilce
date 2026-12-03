<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-banner-light.svg" />
    <img src="assets/hero-banner-light.svg" alt="Projeto Enilce" width="100%" />
  </picture>

  <br />

  <p>
    <img src="https://img.shields.io/badge/Android-8.0%2B-8C3B24?style=flat-square" alt="Android 8.0+" />
    <img src="https://img.shields.io/badge/Canais-Est%C3%A1vel%20%7C%20Pr%C3%A9via%20Beta-235E6F?style=flat-square" alt="Canais Estavel e Previa Beta" />
    <img src="https://img.shields.io/badge/Integridade-SHA--256-2B6E52?style=flat-square" alt="SHA-256 Verificado" />
    <img src="https://img.shields.io/badge/Licen%C3%A7a%20Base-Apache%202.0-5C504A?style=flat-square" alt="Apache 2.0" />
  </p>

  <p>
    <a href="../../releases/latest"><strong>Último Lançamento</strong></a> &nbsp;·&nbsp;
    <a href="../../releases"><strong>Todas as Versões</strong></a> &nbsp;·&nbsp;
    <a href="CHANGELOG.md"><strong>Histórico de Alterações</strong></a> &nbsp;·&nbsp;
    <a href="LICENSE"><strong>Licença</strong></a>
  </p>
</div>

---

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/pillars-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/pillars-light.svg" />
    <img src="assets/pillars-light.svg" alt="Pilares do Projeto Enilce" width="100%" />
  </picture>
</div>

## Visão geral

O **Projeto Enilce** é um leitor e reprodutor editorial de audiolivros pessoais para Android. Artigos, textos e documentos são transformados em capítulos narrados e baixados integralmente para o aparelho, garantindo escuta fluida **sem depender de internet** após o download.

- **Reprodutor editorial vivo:** transição contínua entre o mini reprodutor e a tela cheia, controles expressivos e tema adaptado às cores da capa em execução.
- **Texto e voz em sintonia:** modo **Letra** com acompanhamento palavra por palavra, ajuste fino de sincronia, salto de silêncio e rolagem automática configurável.
- **Experiência feita para leitura:** temas claros (*Papel Pólen*) e escuros (*Tinta Expresso*), suporte amplo a escala de fonte do sistema e alvos táteis acessíveis.
- **Atualizador integrado:** confere novas builds diretamente nas [**Releases**](../../releases), valida assinatura/SHA-256 antes de instalar e mantém os canais separados:
  - **Estável:** recebe exclusivamente versões finais publicadas sem marcação de pré-lançamento.
  - **Prévia Beta:** acompanha versões *beta* e *preview* conforme evoluem.

---

## Downloads por arquitetura (Android)

Em [**Releases**](../../releases), cada lançamento oferece pacotes otimizados para todas as arquiteturas Android além do pacote universal:

| Arquivo | Arquitetura indicada | Observação |
|---|---|---|
| `Enilce-arm64-v8a.apk` | Celulares Android modernos (ARM 64-bit) | Recomendado para a maioria dos smartphones atuais; menor tamanho |
| `Enilce-armeabi-v7a.apk` | Aparelhos ARM 32-bit | Compatibilidade com dispositivos mais antigos |
| `Enilce-x86_64.apk` | Tablets e emuladores x86 64-bit | Melhor desempenho em arquiteturas x86_64 |
| `Enilce-x86.apk` | Ambientes x86 32-bit | Compatibilidade legada x86 |
| `Enilce.apk` | **Universal** (todas as arquiteturas) | Funciona em qualquer dispositivo Android suportado |
| `SHA256SUMS` / `manifest.json` | Verificação criptográfica | Conferência de integridade SHA-256 de todos os pacotes |

> Ao atualizar de dentro do aplicativo (**Configurações → Atualizações do app**), o Enilce escolhe automaticamente o APK ideal para a arquitetura do seu aparelho e confere o SHA-256 antes de abrir o instalador do Android.

---

## Como instalar pela primeira vez

1. Abra [**Releases**](../../releases) e escolha a versão desejada.
2. Baixe `Enilce-arm64-v8a.apk` (ou `Enilce.apk` se tiver dúvida).
3. Autorize a instalação pelo navegador/gerenciador de arquivos caso o Android solicite.
4. Nas atualizações seguintes, basta usar o banner da tela inicial ou **Configurações → Atualizações do app**.

---

## Transparência e privacidade do repositório

Este repositório público distribui exclusivamente **documentação pública, histórico de alterações e pacotes oficiais de instalação**. O código-fonte da aplicação permanece privado.

## Licença e atribuição

Construído sobre a base open source do **Jetcaster** (Android Compose Samples — [Apache License 2.0](LICENSE)).
