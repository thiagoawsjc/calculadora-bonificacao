# Calculadora de Bonificação

Calculadora (PWA) para vendas com bonificação: informe caixas vendidas, kg por caixa e preço do kg, e as caixas bonificadas do **mesmo item** ou de **outro item**. Mostra o % bonificado, o preço médio por kg, o valor da bonificação e o desconto efetivo.

## Como calcula

- Valor da venda = caixas vendidas × kg por caixa × preço do kg
- Valor da bonificação = caixas bonificadas × kg por caixa × preço do kg do item bonificado
- % bonificado (desconto efetivo) = bonificação ÷ (venda + bonificação)
- Preço médio por kg = preço do kg × (1 − desconto)

## Instalar como aplicativo

Publique pelo GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root), abra o link no Chrome e use "Instalar app". Funciona offline (service worker em `sw.js`).
