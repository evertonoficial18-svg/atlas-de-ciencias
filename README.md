# Atlas de Ciências

Portal educacional pessoal de Ciências, cobrindo do **1º ano do Ensino Fundamental** à **3ª série do Ensino Médio** (Biologia, Física e Química), organizado seguindo a BNCC.

## O que tem aqui

- Mapa curricular completo, do 1º ano ao 3º ano do Médio, organizado em "camadas" (Fundamental I → Fundamental II → Médio).
- Conteúdo completo (aula + verificação rápida + lista de exercícios objetivos/discursivos) sendo adicionado gradualmente, tema por tema.
- Sistema de perfil: cada pessoa que usar o site pode ter seu próprio progresso salvo.
- Progresso salvo automaticamente no navegador (localStorage) — fica gravado no dispositivo/navegador usado para acessar o site.

## Como usar

Basta abrir `index.html` no navegador — não precisa de servidor, build ou instalação. É um arquivo único (HTML + CSS + JS).

## Como publicar no GitHub Pages

1. Suba este repositório no GitHub, com o arquivo `index.html` na raiz.
2. Em **Settings → Pages**, escolha **Deploy from a branch**, selecione a branch `main` e a pasta `/ (root)`.
3. Aguarde alguns minutos — o site ficará disponível em `https://seu-usuario.github.io/nome-do-repositorio/`.

## Sobre o progresso salvo

O progresso é salvo com `localStorage`, ou seja, fica gravado **no navegador de cada dispositivo**. Isso significa que:
- Se você limpar os dados de navegação, o progresso será perdido.
- O progresso não é sincronizado entre computadores/celulares diferentes.
- Cada perfil criado (para diferentes pessoas usando o mesmo site) fica salvo separadamente, no mesmo navegador.

## Adicionando novos conteúdos

Cada série é um objeto dentro de `CURRICULUM`, no `<script>` do `index.html`. Um tópico sem conteúdo é apenas um título (string); um tópico com conteúdo é um objeto com `lesson` (aula), `quiz` (verificação rápida) e, opcionalmente, `exercises` (lista de exercícios objetivos e discursivos).
