# 🌸 Minha Loja — Estoque & Preços

Aplicativo para loja de roupas que roda **direto no iPhone** (pelo Safari), sem
precisar de App Store. Feito com cores femininas e suaves (rosa, lavanda e creme).

## O que ele faz

- **👗 Controle de estoque** — cadastre cada peça com categoria, tamanho, cor,
  quantidade, custo e preço de venda. Botões **＋ / −** para dar entrada e baixa
  rapidinho, direto na lista.
- **⚠️ Alerta de estoque baixo** — defina o mínimo de cada peça e a tela inicial
  avisa quando está acabando ou esgotou.
- **🏷️ Controle de preço** — calculadora que sugere o preço de venda a partir do
  custo da peça + custos indiretos + margem de lucro desejada. Também mostra o
  lucro e a margem de cada peça já cadastrada.
- **🧾 Custos indiretos** — um setor só para anotar frete, cabides, sacolas,
  etiquetas, pequenas peças e ajudante/assessora. O total do mês entra
  automaticamente na sugestão de preço (total ÷ peças em estoque).
- **💰 Resumo** — quantas peças você tem, quanto custou o estoque, quanto vale
  se vender tudo e o lucro previsto.
- **🕐 Histórico** — registro automático das últimas entradas e saídas.

Os dados ficam salvos **no próprio aparelho** (localStorage) e o app funciona
**offline** depois do primeiro acesso (service worker).

## Como instalar no iPhone

1. Publique a pasta `loja-roupas/` em qualquer hospedagem (GitHub Pages, Vercel,
   Netlify — todas têm plano grátis).
2. Abra o endereço no **Safari** do iPhone.
3. Toque no botão **Compartilhar** (quadrado com seta para cima).
4. Escolha **"Adicionar à Tela de Início"**.
5. Pronto! O app abre em tela cheia, com ícone próprio, como um aplicativo normal.

> Dica: para testar no computador, basta abrir o `index.html` no navegador.

## Inspiração

O design e as funções foram baseados nos apps de gestão mais elogiados do
mercado: **Sortly** (interface visual e simples, nota ~4,6 na App Store),
**Bling** e **Tiny ERP** (organização por tamanho/cor/categoria e visão
financeira) e **Kyte** (gestão de loja de roupas pelo celular).
