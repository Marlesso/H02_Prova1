# Administra+ — Estudos de Administração

Aplicação web estática em HTML, CSS e JavaScript puro, preparada para publicação no GitHub Pages e instalação como PWA.

## Conteúdo
- Módulo 5 — Teoria Moderna e papel gerencial
- Módulo 6 — Modelo Japonês e Qualidade
- Módulo 7 — Tópicos em Liderança
- Módulo 8 — Estratégia

Cada módulo possui resumos por assunto e um questionário de cinco questões de múltipla escolha, com correção e explicações. O progresso e o tema escolhido ficam salvos no armazenamento local do navegador.

## Publicar no GitHub Pages
1. Crie um repositório no GitHub.
2. Envie todos os arquivos e pastas deste projeto para a raiz do repositório.
3. Abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha a branch `main` e a pasta `/ (root)` e salve.
6. Aguarde a publicação e abra a URL fornecida pelo GitHub.

## PWA e uso offline
A aplicação inclui `manifest.json`, ícones e `sw.js`. O service worker armazena os arquivos essenciais em cache após o primeiro acesso. Para testar instalação e funcionamento offline, acesse a versão publicada por HTTPS (ou use `localhost` durante desenvolvimento). O modo offline fica disponível depois que os arquivos essenciais forem armazenados.

## Arquivos
- `index.html`: estrutura da aplicação
- `style.css`: identidade visual e responsividade
- `app.js`: conteúdo dos módulos, navegação, questionários e progresso
- `manifest.json`: configuração da PWA
- `sw.js`: cache e funcionamento offline
- `icons/`: ícones do aplicativo

## Observação sobre o conteúdo
Os resumos foram elaborados com base nas apostilas dos módulos 5, 6, 7 e 8 e na Série de Exercícios II fornecidas para esta atividade. São materiais de revisão e não substituem a leitura integral das apostilas e do livro-texto indicado pelo professor.
