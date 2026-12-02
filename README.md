# Vitrine de Projetos · SENAI

Site de página única que reúne os sistemas criados pelos alunos do SENAI Guarulhos em aula, com o professor Eduardo Falabella. Cada projeto tem cartão, janela de detalhes (problema, solução, passo a passo, resultado, equipe, tecnologias) e mídia da apresentação (vídeo e PDF).

Sem build, sem dependências, sem framework: HTML + CSS + JavaScript puro em um único `index.html`.

## Projetos (4º termo · 2026)

| Projeto | Resumo |
|---|---|
| FilaZero | Pedidos da cantina pelo celular, para retirar sem fila |
| LookUp | Câmera com IA que confere o uso de EPIs |
| TechCampus | Pedidos, código de retirada, app e máquina automática da AAPM |
| AetherTech | Agendamento de salas com aprovação e tela ESP32 na porta |
| Zyrax Lost | Achados e perdidos digital com sugestão de correspondência |
| SENAI Patrimônio | Registro de uso dos computadores com crachá e QR Code |
| Smart Stock | Controle de notebooks do carrinho com RFID |
| Sistema de BO SENAI | Boletim de ocorrências digital com Telegram e ESP32 |

## Recursos

- Layout *mobile first*, responsivo, com modo claro/escuro automático
- Busca por projeto, aluno ou assunto (ignora acentos) e filtro por ano
- Janela de detalhes em tela cheia no celular e modal no desktop
- Abas Vídeo / PDF / Slides por projeto
- Navegação entre projetos por botões ou setas ← →
- Link direto para um projeto: `index.html#smart-stock`
- Acessível: foco visível, rótulos ARIA, abas navegáveis por teclado, respeita `prefers-reduced-motion`

## Estrutura

```
.
├── index.html          # site inteiro (dados + estilos + scripts)
├── README.md
└── apresentacoes/      # vídeos (.mp4) e PDFs de cada projeto
```

## Como rodar

Basta abrir o `index.html` no navegador. Para testar como no servidor:

```bash
python3 -m http.server 8000
# abra http://localhost:8000
```

## Como adicionar um projeto

1. Coloque o vídeo e/ou PDF em `apresentacoes/` (ex.: `meu-projeto.mp4`).
2. Em `index.html`, copie o **MODELO** do comentário no topo do `<script>` e cole dentro da lista `PROJETOS`.
3. Preencha os campos. Use caminhos **relativos**, sem barra inicial:

```js
{
  nome:"Meu Projeto", ano:2027, termo:"2º termo", cor:"#7BC96F",
  resumo:"Frase curta do cartão.",
  problema:"...", sobre:"...", comoFunciona:["Passo 1","Passo 2"], resultado:"...",
  tags:["Site","ESP32"],
  alunos:[A("Nome Sobrenome")],
  apresentacao:"",                              // link de slides (opcional)
  pdf:"apresentacoes/meu-projeto.pdf",          // opcional
  video:"apresentacoes/meu-projeto.mp4"         // arquivo, YouTube, Vimeo ou Drive
},
```

Campos de mídia podem ficar `""`. A página se reorganiza sozinha (agrupamento por ano/termo, contadores, filtros).

## Publicação

Funciona em qualquer hospedagem estática (GitHub Pages, Netlify, servidor do SENAI). Como os caminhos são relativos, também funciona em subpasta (`usuario.github.io/repo/`).

## Dicas sobre as mídias

A pasta `apresentacoes/` tem cerca de 98 MB. Para o repositório e o carregamento ficarem leves:

```bash
# reduzir um vídeo (H.264, 720p)
ffmpeg -i entrada.mp4 -vf scale=-2:720 -crf 28 -preset slow -movflags +faststart saida.mp4
```

- `+faststart` faz o vídeo começar a tocar antes de baixar por completo.
- Acima de 100 MB por arquivo, o GitHub exige Git LFS.
- Vídeos longos podem ser enviados ao YouTube (não listado) e usados só pelo link.

## Limitações conhecidas

- PDF dentro da página: o Android e alguns navegadores móveis não exibem PDF em `<iframe>`. Por isso existe o link "Abrir / baixar PDF".
- As fontes vêm do Google Fonts; sem internet, usa-se a fonte do sistema.
- A janela usa `<dialog>`; precisa de navegador de 2022 em diante (Chrome 37+, Safari 15.4+, Firefox 98+).

## Créditos

Projetos desenvolvidos pelos alunos do SENAI Guarulhos, 4º termo, 2026. Orientação: prof. Eduardo Falabella.