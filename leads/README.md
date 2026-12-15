# Gerenciador de Leads Inperson — PWA independente

App de captação de leads da Inperson, instalável e independente do Muse.
Identidade oficial: fundo #010510, linhas finas azuis, ícone iP oficial (sem redesenho).

## Arquivos
- `index.html` — app completo (HTML/CSS/JS em um arquivo)
- `manifest.webmanifest` — manifesto de instalação
- `sw.js` — service worker (instalação e uso offline)
- `icons/` — ícones 180/192/512 e maskable, gerados do iP oficial

## Como usar agora (local)
Sirva a pasta com qualquer servidor estático, por exemplo:
`python3 -m http.server 8000` dentro desta pasta e abra `http://localhost:8000`.
Abrir o `index.html` direto pelo arquivo também funciona para testar, mas a
instalação como app e o modo offline exigem http(s).

No primeiro acesso, defina a senha local. Ela é guardada com hash (SHA-256)
neste aparelho. É proteção local, não é login de servidor.

## Como instalar
- **Windows/Mac (Chrome ou Edge):** abra o endereço do app, menu ⋮ →
  "Instalar aplicativo" (ou o botão "Instalar no aparelho" no topo, quando
  o navegador oferecer). Vira um app na área de trabalho, funciona offline.
- **Android (Chrome):** menu ⋮ → "Instalar app" / "Adicionar à tela inicial".
- **iPhone (Safari):** Compartilhar → "Adicionar à Tela de Início".

## Funcionalidades
- Painel: leads no período, custo por lead, conversão, custo por venda,
  1ª resposta média, valor em aberto, leads por dia, por canal, funil,
  fila de 1º contato e desempenho por campanha. Período 7/30/90 dias.
- Fila de 1º contato com tempo de espera colorido (verde ≤15 min,
  amarelo ≤60 min, vermelho acima), Chamar no WhatsApp, Já falei,
  Descartar com desfazer.
- Funil por etapas: Novo → Em contato → Qualificado → Agendado →
  Diagnóstico → Proposta → Cliente (+ Descartado), com botão Avançar.
- Leads: busca, filtros de canal/etapa/campanha, ficha completa com
  origem, respostas do formulário, histórico, prioridade, temperatura,
  valor estimado, próximo passo e mensagens humanizadas prontas
  (boas-vindas, correção com desculpas, lembrete, pós-diagnóstico,
  retomada), todas com link do formulário
  https://inpersonaltec.com.br/diagnostico-ia/perguntas/ e contato
  vinculado (71) 98163-4152.
- Tarefas/follow-ups com prazo e prioridade.
- Campanhas com utm_campaign fixo gerado do nome e link rastreável copiável.
- Investimento: lançamento manual (data, valor, canal, campanha),
  gráficos por mês e por canal — alimenta custo por lead/venda.
- Central de Ações: resumo do dia, follow-ups automáticos de leads
  parados, backup JSON, exportar CSV, importar JSON, trocar senha.

## Limitações (honestas)
- **Dados locais por aparelho** (localStorage): cada computador/celular
  tem sua cópia; não sincroniza entre aparelhos e limpar os dados do
  navegador apaga tudo. Use Exportar JSON como backup com frequência.
- A senha é só uma trava local neste aparelho, não protege os dados
  contra quem tem acesso ao aparelho desbloqueado.
- Sem servidor, não há captura automática de leads nem notificação
  push: o cadastro é manual ou por importação, e o Muse continua
  vigiando as respostas do formulário pelo WhatsApp.

## Versões
- **1.1.0 (15/12/2026)** — padrão premium Inperson: marca oficial (iP extraído do site), fonte Jost,
  painéis de vidro, gráficos animados, tabelas em cartões no celular, funil com arrastar e soltar,
  ficha em tela cheia, busca sem acento, importação que soma ou substitui, senha com olho e
  confirmação, telas de cadastro que só fecham por ação. Ícones enviados (antes faltavam e o app
  não instalava). Service worker com rede primeiro na página: versão nova chega sozinha.
  Os dados de exemplo saíram do código público; quem precisa da primeira lead importa
  `Projects\INPERSON\leads-dados\primeira-lead-2026-12-15.json` (arquivo local, fora do site).
- **1.0.0 (15/12/2026)** — primeira versão.

## Publicação
Publicado em https://inpersonaltec.com.br/leads/ (GitHub Pages, repositório `Isaacns/inperson-landing`).
A cada versão: subir `VERSAO`/`NOVIDADES` no `index.html` e o nome do `CACHE` no `sw.js`.

## Próximo passo: sincronizar (Supabase)
Criar tabelas `leads`, `campanhas`, `gastos`, `tarefas` com login do Isaac (RLS), trocar o
localStorage por chamadas à API e ligar a captura automática (formulário e WhatsApp gravando
direto no banco, com notificação). É o mesmo padrão da Central Elite.
