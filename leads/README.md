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

Entrada com o e-mail e a senha da conta INPERSON/VIZIO (Supabase vizio-core). Só os logins da
tabela `inperson_leads.acesso` enxergam os dados (hoje, só o Isaac).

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
  parados, backup JSON, exportar CSV, importar JSON, sincronizar agora e sair da conta.

## Nuvem e sincronização (desde 1.2.0)
- Banco: projeto Supabase **vizio-core**, schema `inperson_leads`, tabelas `leads`, `campanhas`,
  `gastos`, `tarefas` (`id` do app + `dados` jsonb idêntico ao do aparelho + `excluido_em`).
  DDL versionado em `Projects\INPERSON\leads-supabase\`.
- RLS: ler/criar/alterar só com linha em `inperson_leads.acesso`; não existe DELETE (excluir = marcar
  `excluido_em`). O anônimo não acessa nada do schema.
- O app pinta na hora com a cópia do aparelho (`inperson-leads-v1`, mesmo formato) e sincroniza em
  segundo plano: envio 1,5 s após cada gravação, recebimento ao abrir, ao voltar para a aba, ao voltar
  a conexão e a cada 60 s. Sem internet, as alterações esperam em `inperson-leads-fila`.
- Conflito: o app recebe antes de enviar; no mesmo lead os históricos dos dois aparelhos são unidos e,
  nos demais campos, vale a última gravação enviada. Exclusão feita em outro aparelho vence a edição pendente.
- Primeira entrada de cada aparelho: guarda uma cópia da base no aparelho (Ações → Cópia anterior à nuvem) e
  baixa um backup JSON; no lead que existe nos dois lados fica a versão com atividade mais recente, com os
  históricos unidos; o resto sobe.
- Captura automática do formulário do diagnóstico: fase 2 (RPC `captar_formulario` pronta no banco, porta
  anônima fechada até a publicação; patch do formulário em `INPERSON\leads-supabase\fase-2-formulario\`).

## Limitações (honestas)
- Sem notificação push: alteração de outro aparelho aparece no próximo ciclo (até 60 s com o app aberto).
- Com uma ficha aberta, o recebimento espera a ficha fechar.
- A senha é a da conta do vizio-core; trocar a senha pelo app troca para todos os sistemas desse login.

## Versões
- **1.2.0 (15/12/2026)** — sincronização entre aparelhos (Supabase vizio-core, schema
  `inperson_leads`), login da conta no lugar da senha local, fila offline, migração única da base
  do aparelho com backup, selo de sincronização no topo, troca de senha da conta.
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
