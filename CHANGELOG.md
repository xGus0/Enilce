# Histórico de alterações — Projeto Enilce

Registro padronizado (*Conventional Commits*) das entregas públicas do aplicativo.

## [0.2.0] — Fundação editorial e biblioteca offline
- `feat(library)`: cria estrutura offline-first de edições, capítulos e biblioteca local
- `feat(create)`: adiciona criação em lote a partir de textos, links e compartilhamento do sistema

## [0.2.5] — Reprodutor Media3 e sincronia de letras
- `feat(player)`: integra reprodutor contínuo entre MiniPlayer e tela cheia com física suave
- `feat(lyrics)`: adiciona acompanhamento palavra por palavra sincronizado em tela dedicada
- `feat(theme)`: aplica paleta dinâmica extraída da capa do capítulo em reprodução

## [0.3.0-alpha] — Identidade Projeto Enilce e acessibilidade
- `feat(brand)`: adota identidade visual editorial do Projeto Enilce em variantes claro e escuro
- `feat(theme)`: inclui paletas Papel Pólen e Tinta Expresso com contraste acessível WCAG

## [0.3.0] — Estabilidade offline, privacidade e acessibilidade
- `fix(auth)`: preserva sessão autenticada quando o aparelho está offline ou sem conexão estável
- `fix(ui)`: corrige quebras em escala de fonte elevada (`1.5x`) e garante alvos táteis ≥ 48dp
- `feat(privacy)`: adiciona seção clara de uso de dados e proteção de capturas de tela
- `feat(ui)`: adiciona animações por estágio durante a criação de audiolivros e progresso animado
- `feat(ui)`: exibe estimativa de tempo restante e bloqueia toque acidental em edições em preparo
- `fix(audio)`: aprimora processamento contínuo de artigos longos durante a preparação

## [0.3.1-beta.2] — Atualizador integrado pelo GitHub
- `feat(update)`: adiciona tela editorial de atualização com barra ondulada e registro de alterações
- `feat(update)`: separa automaticamente os canais Estável (apenas finais) e Prévia Beta
- `feat(update)`: verifica assinatura de pacote e integridade SHA-256 antes da instalação nativa

## [0.3.1-beta.3] — Pacotes multi-arquitetura e seleção inteligente
- `feat(build)`: gera APKs dedicados para `arm64-v8a`, `armeabi-v7a`, `x86_64`, `x86` e universal (`Enilce.apk`)
- `feat(update)`: seleciona automaticamente o APK compatível com a arquitetura do aparelho e valida `SHA256SUMS`
- `docs(readme)`: renova página inicial pública com apresentação visual adaptável a tema claro e escuro
