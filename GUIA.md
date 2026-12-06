# Guia passo a passo: seu site acadêmico em 15 minutos

Este guia é para quem nunca usou GitHub. Tudo é feito no navegador, sem instalar nada.
O resultado é um site gratuito, no endereço `https://SEU-USUARIO.github.io`.

---

## 1. Criar uma conta no GitHub

1. Acesse **github.com** e clique em **Sign up**.
2. Escolha um nome de usuário curto. Ele vai aparecer no endereço do site
   (por exemplo, `anaexemplo` → `https://anaexemplo.github.io`).
3. Confirme o e-mail. Se você já tem conta, pule esta etapa.

## 2. Copiar o modelo para a sua conta

1. Abra a página deste modelo no GitHub (a página onde você está lendo este guia).
2. Clique no botão verde **Use this template**, no alto à direita, e depois em **Create a new repository**.
3. Em **Repository name**, escreva exatamente `SEU-USUARIO.github.io`, trocando `SEU-USUARIO` pelo
   seu nome de usuário (por exemplo, `anaexemplo.github.io`).
4. Deixe marcado **Public**.
5. Clique em **Create repository**.

Agora você tem uma cópia do modelo que é só sua. Nada do que você mudar afeta o modelo nem o site de outras pessoas.

## 3. Ligar o site

1. Na página do seu repositório, clique em **Settings** (na barra de abas, com ícone de engrenagem).
2. No menu da esquerda, clique em **Pages**.
3. Em **Source**, escolha **Deploy from a branch**.
4. Em **Branch**, escolha **main** e a pasta **/ (root)**, e clique em **Save**.
5. Espere um ou dois minutos e abra `https://SEU-USUARIO.github.io`.

O site vai aparecer com os dados de exemplo da "Ana Exemplo". O próximo passo é trocá-los pelos seus.

> No celular: use o navegador (não o aplicativo do GitHub). Se não encontrar **Settings**, ative
> "Versão para computador" no menu do navegador.

## 4. Colocar os seus dados

Os dados ficam na pasta **data**. Cada arquivo cuida de uma parte do site:

| arquivo | o que contém |
|---|---|
| `site.yml` | nome, e-mail, cores, textos da página inicial, páginas e rodapé |
| `publications.yml` | artigos, preprints, teses, trabalhos em andamento |
| `talks.yml` | palestras |
| `teaching.yml` | disciplinas por semestre |
| `students.yml` | orientandos |
| `links.yml` | links úteis |

**Para editar um arquivo:**

1. Clique na pasta **data** e depois no arquivo (por exemplo `site.yml`).
2. Clique no **lápis ✎**, no alto à direita do arquivo.
3. Troque o texto de exemplo pelo seu.
4. Clique no botão verde **Commit changes…** e, na janela que abrir, de novo em **Commit changes**.
5. Em um ou dois minutos o site é atualizado. Se não mudar, recarregue a página (no computador, Ctrl+Shift+R).

Comece pelo `site.yml`: troque o nome, o e-mail, o subtítulo e o texto de apresentação.
Depois passe para os outros arquivos, um de cada vez.

## 5. Regras para não errar

Os arquivos estão no formato YAML. Ele é simples, mas tem quatro regras:

1. **Recuo com espaços, nunca com Tab.** Copie a linha de cima e mantenha o mesmo número de espaços.
2. **Copie um item existente para criar outro.** Para uma publicação nova, copie um bloco que começa
   com `- type:` e troque os campos.
3. **Use aspas quando o texto tiver dois-pontos (`:`) ou `#`**, ou quando começar com `[`, `{`, `*` ou `-`:
   `title: "Grupos: uma introdução"`.
4. **Linhas que começam com `#` são comentários.** O site as ignora. Tirar o `#` "liga" a linha.

Nos textos você pode usar:

- `**negrito**`, `*itálico*`, `[texto do link](https://endereço)`;
- fórmulas em LaTeX: `$x^2$` no meio do texto, ou `$$\sum_{n\ge1} 1/n^2$$` num parágrafo próprio;
- uma linha em branco para começar outro parágrafo.

## 6. Se algo der errado

- **O site mostra "Could not read data/site.yml"** ou fica em "Loading…": provavelmente um erro de
  recuo ou de aspas no último arquivo que você editou. Abra o arquivo, procure a linha que mudou e
  compare com as linhas vizinhas.
- **Uma seção sumiu:** os blocos somem sozinhos quando o arquivo de dados está vazio. Confira o arquivo.
- **Desfazer uma mudança:** no arquivo, clique em **History** (relógio), abra a versão anterior e copie o
  texto de volta.
- **Testar um YAML antes de salvar:** cole o texto em um validador on-line de YAML e veja se ele aponta erros.

## 7. Personalizar

- **Cores:** no `site.yml` há oito paletas prontas em comentário. Comente a atual e tire o `#` de outra.
- **Fontes:** escolha no Google Fonts e preencha `fonts` no `site.yml`.
- **Foto e logo:** envie o arquivo para a pasta **assets** (**Add file → Upload files**) e escreva o nome
  dele no campo correspondente (`photo`, `header_logo` ou `footer.logo`).
- **Páginas e blocos:** mude a ordem, esconda com `hide: true` ou crie páginas novas. Os tipos de bloco
  estão no [README.md](README.md).
- **Domínio próprio** (por exemplo `seunome.mat.br`): veja a seção "Usar um domínio próprio" do README.

## 8. Receber melhorias do modelo

Seu site é uma cópia independente. Se o modelo ganhar uma melhoria, basta copiar os arquivos
`assets/site.js` e `assets/site.css` do modelo para o seu repositório. Os seus dados, em `data/`,
continuam iguais.
