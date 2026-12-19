# Poetria — Atelier de Poesia e Diagramação

O **Poetria** é uma aplicação web leve, elegante e autocontida (arquivo único HTML) projetada para poetas, escritores e editores independentes escreverem, organizarem e diagramarem livros de poesia com visualização em tempo real e exportação profissional para impressão/PDF.

---

## ✨ Funcionalidades Principais

### ✍️ Escrita & Organização

* **Editor Focado:** Escreva título, epígrafe/dedicatória opcional e versos com contagem ao vivo de **palavras, versos, estrofes e caracteres**.
* **Organização por Drag & Drop:** Reordene poemas/capítulos na barra lateral facilmente (com suporte ao `Sortable.js`).
* **Formatação Individual por Poema:**
  * 7 famílias tipográficas: *EB Garamond*, *Lora*, *Cinzel*, *Merriweather*, *Dancing Script*, *Inter* e *Fira Code*.
  * Alinhamento à esquerda, centralizado ou à direita.
  * Opção de **Capitular** (primeira letra destacada na primeira estrofe).
  * Controle de **Quebra de Página** individual na impressão.
* **Salvamento Automático:** Todo o projeto é salvo automaticamente no `localStorage` do navegador.
* **Tema Claro e Escuro:** Interface confortável para escrita diurna ou noturna.

### 📖 Diagramação & Visualização

* **Modos de Visualização:** Alterne entre *Escrita*, *Diagramação* e *Dividido* (editor + pré-visualização lado a lado).
* **6 Formatos de Página:**
  * Brochura `6 × 9 pol` (`152 × 229 mm`)
  * `A5` (`148 × 210 mm`)
  * Bolso / Pocket (`115 × 175 mm`)
  * `A4` (`210 × 297 mm`)
  * Quadrado (`200 × 200 mm`)
  * Digital E-Reader (`9:16`)
* **4 Estilos Editoriais:** *Clássico Editorial*, *Minimalista Contemporâneo*, *Literário com Moldura* e *Revista / Zine*.
* **Numeração de Páginas:** Arábicos (`1, 2, 3`), Romanos (`I, II, III`) ou oculta.
* **Divisores de Estrofes:** Ornamento (`❦`), Estrelas (`✦ ✦ ✦`), Linha Sutil ou sem divisor.
* **Designer de Capa Integrado:** Personalize autor, subtítulo, paleta de cores de fundo e estilo de moldura (*Borda Dupla Dourada*, *Minimalista*, *Cantos Vintage* ou *Sem Moldura*), com aplicação fiel na pré-visualização e na impressão.

### 🖨️ Impressão & Exportação

* **Impressão / PDF Corrigida e Dedicada:** Usa um contêiner exclusivo (`#print-book-container`) e regras `@page` dinâmicas para gerar o livro sem elementos da interface.
* **Modal de Configurações de Impressão:**
  * Escolha do tamanho do papel e do estilo editorial.
  * Margens configuráveis: *Estreita (12 mm)*, *Padrão (18 mm)* ou *Ampla / Espelhada (24 mm)*.
  * Escopo: **Livro Completo** ou **Apenas Página / Poema Atual**.
  * Inclusão opcional da **Capa** (com cores exatas via `print-color-adjust: exact`) e de **Sumário (Índice)** automático.
* **Backup & Portabilidade:**
  * **Exportar / Importar Projeto (`.json`)** para guardar ou transferir seu livro entre dispositivos.
  * **Exportar Texto Formatado (`.txt`)** para uso em outros editores ou e-readers.

---

## 🚀 Como Usar

1. Baixe ou abra o arquivo `index.html` em qualquer navegador moderno (Chrome, Edge, Firefox ou Safari).
   * Não é necessário instalar dependências ou rodar servidor local (as fontes e bibliotecas são carregadas via CDN).
2. Edite o **título do livro** no topo da tela e adicione/organize seus poemas na barra lateral esquerda.
3. Clique em **Capa** (na barra de diagramação) para personalizar autor, subtítulo, cor e moldura.
4. Ajuste o formato do papel, estilo editorial, numeração e divisores na aba **Diagramação**.
5. Quando quiser gerar o PDF:
   * Clique em **Imprimir / PDF** (ou acesse **Exportar → Configurações de Impressão** para ajustar margens, sumário e escopo).
   * Na janela de impressão do navegador, selecione **"Salvar como PDF"** e ative **"Gráficos de segundo plano"** para preservar as cores da capa.

---

## 🛠️ Tecnologias Utilizadas

* **HTML5** & **JavaScript (ES6+)**
* **[Tailwind CSS](https://tailwindcss.com/)** (estilização utilitária e modo escuro)
* **[Google Fonts](https://fonts.google.com/)** (*Cinzel*, *Dancing Script*, *EB Garamond*, *Fira Code*, *Inter*, *Lora*, *Merriweather*)
* **[Font Awesome 6](https://fontawesome.com/)** (ícones)
* **[Sortable.js](https://sortablejs.github.io/Sortable/)** (reordenação por arrastar e soltar)

---

## 📄 Licença

Uso livre para fins pessoais, criativos e editoriais.
