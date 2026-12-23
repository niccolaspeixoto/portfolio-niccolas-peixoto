# Niccolas Peixoto — Sites e sistemas sob medida

Site de página única para apresentar meu trabalho a pequenos e médios negócios
locais: sites institucionais e sistemas de gestão (agenda, clientes, estoque e
financeiro).

🔗 **No ar:** https://niccolaspeixoto.com/

---

## Tecnologias

- **React 19** e **Vite**
- **Framer Motion** para as animações e **Lenis** para a rolagem suave
- CSS próprio por seção, com **Tailwind CSS 4** e componentes **shadcn** / **MicroKit**
- **Lucide** para os ícones
- Fontes Archivo e Geist servidas pelo próprio site

---

## Rodando

É preciso ter o [Node.js](https://nodejs.org/) instalado (versão 20.19+ ou 22.12+).

```bash
git clone https://github.com/niccolaspeixoto/portfolio-niccolas-peixoto.git
cd portfolio-niccolas-peixoto
npm install
npm run dev      # http://localhost:5173
npm run build    # gera a pasta dist/
npm run preview  # testa o build antes de publicar
npm run lint     # oxlint
```

---

## Seções da página

| Ordem | Seção | Arquivo em `src/sections/` |
|---|---|---|
| 1 | Abertura | `Hero.jsx` |
| 2 | Demonstração de um sistema (dados fictícios) | `Demonstracao.jsx` |
| 3 | Problemas e soluções | `Problemas.jsx` |
| 4 | Com e sem sistema | `PorQueSistema.jsx` |
| 5 | O que um sistema faz | `Sistema.jsx` |
| 6 | Projetos | `Projetos.jsx` |
| 7 | Faixa de frases | `FaixaCinetica.jsx` |
| 8 | Diferenciais | `Diferenciais.jsx` |
| 9 | Como funciona | `Processo.jsx` |
| 10 | Chamada para contato | `Chamada.jsx` |

---

## Projetos em destaque

- [F.A Automóveis](https://www.faautomoveis.com.br/) — site com estoque e sistema de gestão
- [Thalita Kuesteis Studio](https://thalitakuesteis.com.br/) — site institucional com agendamento
- [Resenha Gastrobar](https://resenhagastrobar.com.br/) — landing page
- [Arena Pro Beach](https://arenaprobeach.com/) — site institucional

---

## Onde mexer

### Textos, contatos e projetos

Os textos do site ficam em **`src/data/conteudo.js`**: títulos, telefone,
e-mail, redes, projetos e etapas do processo. O número do WhatsApp está em
`TELEFONE` e a mensagem inicial em `MENSAGEM_PADRAO`.

O título da aba, a descrição para o Google e a prévia de compartilhamento ficam
no **`index.html`**.

### Cores e tipografia

No bloco `:root` de **`src/styles/global.css`**.

### Foto

Substitua **`public/niccolas.jpg`** e ajuste `width` e `height` em
`src/sections/Hero.jsx` para as dimensões da nova imagem.

### Novo projeto

1. Coloque o print em `public/projetos/`.
2. Acrescente o item em `projetos.itens`, em `src/data/conteudo.js`. A ordem da
   lista é a ordem na tela.

---

## Estrutura

```
public/            foto, imagem de compartilhamento, favicon e prints
src/
├─ data/           conteudo.js (textos do site)
├─ sections/       seções da página
├─ components/     navegação, rodapé, efeitos e painel de demonstração
├─ lib/            hooks e variantes de animação
├─ styles/         global.css
├─ App.jsx         ordem das seções
└─ main.jsx        ponto de entrada
```

---

## Autor

**Niccolas Peixoto**

- [LinkedIn](https://www.linkedin.com/in/niccolas-peixoto/)
- [GitHub](https://github.com/niccolaspeixoto)
