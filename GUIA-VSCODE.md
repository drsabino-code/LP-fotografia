# Guia — Editar e publicar a landing page no VSCode

Sua copy do curso de HOF já está aplicada no template (`index.html`), mantendo todo o design e as animações originais. Este guia mostra como abrir, editar, visualizar e publicar.

---

## 1. O que instalar

1. **VSCode** — https://code.visualstudio.com (grátis)
2. Dentro do VSCode, instale a extensão **Live Server** (autor: Ritwick Dey):
   - Abra a aba de extensões (ícone de blocos na lateral, ou `Ctrl+Shift+X`)
   - Pesquise "Live Server" → **Install**

Só isso. Não precisa de Node, nem de nada além disso — é HTML/CSS/JS puro.

---

## 2. Abrir o projeto

1. Descompacte o `landing-page-hof.zip`.
2. No VSCode: **Arquivo → Abrir Pasta** → selecione a pasta `landing-page-hof`.
3. A estrutura é esta:
   ```
   landing-page-hof/
   ├── index.html          ← toda a copy e estrutura da página
   └── assets/
       ├── css/            ← estilos (cores, fontes, animações)
       ├── js/             ← animações
       └── img/            ← imagens (TROCAR pelas suas)
   ```

## 3. Visualizar em tempo real

- Clique com o botão direito no `index.html` → **Open with Live Server**
- Abre no navegador e **atualiza sozinho** cada vez que você salva (`Ctrl+S`). É assim que você vê a página tomando forma enquanto edita.

---

## 4. O que você PRECISA preencher antes de publicar

Use `Ctrl+F` dentro do `index.html` pra achar cada item:

| # | Buscar por | O que fazer |
|---|-----------|-------------|
| 1 | `COLE_AQUI_O_LINK_DO_CHECKOUT_EDUZZ` | Trocar pelo link real do seu checkout na Eduzz. É o botão de compra principal. |
| 2 | `Seu Nome Aqui` | Seu nome (seção "Sobre o criador"). |
| 3 | `placehold.co/300x380` | Trocar pela sua foto — veja o passo 5. |
| 4 | `De R$ 197` | Preço "âncora" riscado. Ajuste ou remova essa linha se não quiser âncora. O preço real (R$ 97) já está certo logo abaixo. |
| 5 | `Fotografia que` | Nome/marca no rodapé — troque se tiver uma marca própria. |
| 6 | Bloco "Sobre o criador" | Já adaptei o texto pro contexto de HOF, mas personalize com suas credenciais reais (formação, tempo de atuação, resultados). É o que mais sustenta a conversão. |

---

## 5. Trocar as imagens (importante)

As imagens atuais são do template antigo. Substitua os arquivos dentro de `assets/img/` **mantendo exatamente o mesmo nome** (assim você não precisa mexer no código):

| Arquivo | Onde aparece | O que colocar |
|---------|-------------|---------------|
| `capadesktop.jpg` | Fundo do topo (desktop) | Sua imagem de capa horizontal. O ideal é um antes/depois forte ou uma foto sua trabalhada. |
| `CAPA CELULAR.png` | Topo no celular | Versão vertical da capa. |
| `depoimento (1).jpg` | Carrossel de prova social | Print de depoimento real. |

**Dica:** hoje o carrossel repete a mesma imagem de depoimento várias vezes. Quando tiver prints reais, coloque vários arquivos (`depoimento (2).jpg`, etc.) e troque os `src` no bloco da **SEÇÃO 4 — PROVA SOCIAL** do `index.html`. Enquanto não tiver depoimento nenhum, o mais honesto é esconder essa seção (comente o bloco com `<!-- ... -->`) e reativar quando tiver.

---

## 6. (Opcional) Trocar a paleta para dourado/preto

O template vem em rosa. Se quiser alinhar com a identidade dourado/preto do curso, abra `assets/css/variables.css` e troque estas linhas no bloco `:root`:

```css
--kit-primary: #C9A227;
--kit-primary-light: #E8C766;
--kit-primary-hover: #B8901F;
--kit-primary-glow: rgba(201, 162, 39, 0.22);
--kit-primary-subtle: rgba(201, 162, 39, 0.20);

--kit-gradient-accent-text: linear-gradient(90deg, #C9A227 0%, #E8C766 100%);
--kit-gradient-btn: radial-gradient(38.67% 91.17% at 50% 8.83%, #E8C766 0%, #C9A227 100%);
--kit-gradient-icon: linear-gradient(150deg, #E8C766 0%, #C9A227 100%);
```

Salve e o site inteiro muda de cor de uma vez.

---

## 7. Publicar

Depois de tudo ajustado, escolha uma opção:

- **Mais simples (grátis):** arraste a pasta `landing-page-hof` para o https://app.netlify.com/drop — ele te dá um link no ar em segundos. Depois dá pra ligar seu domínio próprio.
- **Alternativas:** Vercel, Cloudflare Pages, ou a hospedagem que você já usar (subir os arquivos por FTP na pasta pública).
- O botão de compra leva pro checkout da Eduzz (item 1), então a página pode ficar em qualquer lugar — ela só precisa estar no ar e apontar pro checkout.

> Uma coisa de cada vez: primeiro o link do checkout e as imagens (itens 1 e 5), que é o mínimo pra página funcionar de verdade. O resto dá pra ir refinando com a página já no ar.
