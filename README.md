# Agentes do Zeghir — página web

Página estática (HTML/CSS/JS puro, sem build) com os **51 especialistas**
do Sistema Agentes, em 9 departamentos: escolha o agente, toque numa
tarefa rápida ou descreva a tarefa, escolha a forma de entrega
(entrega completa, resumo direto, passo a passo, texto pronto para
copiar, tabela comparativa, plano de ação, **vídeo** ou **foto**) e
copie/compartilhe o comando pronto para mandar ao Jarvis no chat.

A página só monta o pedido — quem executa é o Jarvis, com memória,
sistemas e pesquisa, devolvendo o resultado aguardando aprovação.
Nada é postado sem aprovação.

## Arquivos

- `index.html` — página completa e autossuficiente (dados dos 51
  agentes embutidos; única dependência externa é a fonte do Google).
- `agentes.json` — lista dos 51 agentes (nome, cargo, departamento,
  descrição e tarefas rápidas), fonte para atualizar a página.
- `netlify.toml` — publicação da raiz, sem comando de build.

## Publicação (a fazer)

- GitHub: criar repositório na conta `samyrmaciel` e subir estes arquivos.
- Netlify: site conectado ao repositório, sem comando de build,
  pasta de publicação = raiz do repositório (mesmo esquema do painel
  do Mengão em 1 Minuto).
