# 📜 Poetria — Atelier de Poesia e Diagramação

O **Poetria** é uma aplicação web *client-side* projetada para poetas, escritores e editores independentes escreverem, organizarem e diagramarem livros de poesia diretamente no navegador. Com foco em tipografia literária, estética clássica de pergaminho e pré-visualização editorial em tempo real, a ferramenta permite transformar versos soltos em uma obra pronta para impressão ou leitura digital.

---

## ✨ Funcionalidades

- **Editor Literário Especializado:**
  - Suporte a título, epígrafe/dedicatória e corpo do poema com contagem em tempo real de **palavras, versos, estrofes e caracteres**.
  - **Estilização Individual por Poema:** Escolha entre 6 fontes literárias (*EB Garamond*, *Lora*, *Cinzel*, *Dancing Script*, *Inter* e *Fira Code*), alinhamento (esquerda, centro, direita), letra **capitular** decorativa e controle de **quebra de página**.
- **Organização com Drag & Drop:**
  - Gerencie capítulos e poemas na barra lateral e reordene a sequência do livro arrastando os itens com o mouse (via *SortableJS*).
- **Simulador de Diagramação Editorial (Live Preview):**
  - Visualize o livro paginado em tempo real em 3 proporções editoriais: **Brochura (6x9 pol)**, **Formato A5 (14,8 x 21 cm)** e **Digital / E-Reader (9:16)**.
  - Personalize a **numeração de páginas** (Arábicos `1, 2, 3`, Romanos `I, II, III` ou sem numeração) e **divisores ornamentais** (`❦`, `✦ ✦ ✦` ou linha sutil).
- **Designer de Capa Integrado:**
  - Modal dedicado para configurar autor, subtítulo, paletas de cores clássicas (Âmbar, Noite Estrelada, Verde Poético, Vinho e Pergaminho) e molduras ornamentadas.
- **Modos de Visualização e Tema:**
  - Alterne entre os modos **Escrita**, **Diagramação** e **Tela Dividida (Split View)**, além de suporte completo a **Modo Claro (Pergaminho)** e **Modo Escuro (Dark Mode)**.
- **Persistência e Exportação:**
  - **Salvamento Automático** contínuo no `localStorage` do navegador.
  - Exportação direta para **PDF / Impressão** (com CSS `@media print` otimizado para A5), **Backup do Projeto (`.json`)** com suporte a reimportação, e exportação de texto formatado para **ePub**.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5 & CSS3** — Estrutura semântica, *aspect-ratios* editoriais, estilização de capitulares (`::first-letter`) e regras `@media print`.
- **Tailwind CSS (via CDN)** — Estilização utilitária, paletas personalizadas (`parchment` e `ink`) e suporte nativo a `darkMode`.
- **JavaScript (Vanilla JS)** — Gerenciamento de estado da obra, motor de paginação, persistência via `localStorage` e exportação de arquivos.
- **[SortableJS](
