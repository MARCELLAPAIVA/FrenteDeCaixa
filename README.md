# PDV Baratão do Royal

Sistema de ponto de venda (PDV) em uma única página HTML, com dados salvos no Supabase. Hospedado na Vercel. Precisa de internet para funcionar.

---

## 1. Arquivos

Todos devem ficar **na mesma pasta** da Vercel.

| Arquivo | Para que serve |
|---|---|
| `pdv.html` | O sistema inteiro (se a Vercel espera `index.html`, renomeie). |
| `manifest.json` | Nome, cor e ícones do atalho instalado. |
| `favicon.ico`, `icon-32.png`, `icon-64.png` | Ícone da aba do navegador. |
| `icon-180.png` | Ícone no iPhone/iPad. |
| `icon-192.png`, `icon-512.png` | Ícones do atalho instalado. |
| `icon-maskable-192.png`, `icon-maskable-512.png` | Ícones para Android, com fundo amarelo. |
| `README.md` | Este arquivo (não precisa subir). |

---

## 2. Primeiro acesso

1. Abra o endereço da Vercel e entre com e-mail e senha (usuário criado no Supabase, em Authentication).
2. Em **Produtos**, confira o nome da loja (aparece no recibo) e cadastre ou importe os produtos.
3. Em **Caixa**, informe o valor inicial em dinheiro e abra o caixa.
4. Abra o **Modo PDV (F3)** e comece a vender.

---

## 3. Telas

### Modo PDV (F3 entra, F1 volta ao painel)
- Campo de busca: digite o nome ou bipe o código de barras e tecle Enter. Os produtos achados aparecem como botões.
- Lista da venda à direita, com `−` e `+` para a quantidade e `✕` para remover.
- **Finalizar (F4)** abre a janela de pagamento.
- **Reimprimir última (F2)** imprime o recibo da última venda não cancelada.
- Após concluir a venda aparece o recibo. **Esc** fecha, ou bipar o próximo produto também fecha.

### Pagamento
- Formas: dinheiro, Pix, débito, crédito e voucher. A compra pode ser dividida entre elas.
- O que não for informado em Pix, débito, crédito ou voucher é considerado **dinheiro**.
- Acréscimos: **débito + R$ 1,00**, **crédito e voucher + 5%** (sobre o valor pago em cada forma).
- **Desconto manual** opcional, em R$ ou %.
- Campo de dinheiro recebido calcula o troco. Botões de valores rápidos: Exato, 10, 20, 50, 100.
- Embaixo aparecem **Total em dinheiro**, **Total no Pix** e **Total no cartão** (com o acréscimo já somado) e o **Total a cobrar**.

### Produtos
- Cadastro com nome, código de barras, preço, custo, estoque, estoque mínimo e promoção.
- **Promoção "leve N por R$ X":** produtos com a mesma regra se somam sozinhos na venda. No PDV existe o botão `sem` para tirar o combo de um item.
- **Importar planilha (.csv)** com as colunas `nome;ean;preco;estoque`. Produtos com EAN que já existe são ignorados. A opção "Apagar todos os produtos atuais" substitui a lista (pede confirmação). Produtos importados sem preço ficam marcados "conferir preço".
- **Baixar backup (.json):** produtos, contas, configuração e caixa. **Não inclui as vendas.**

### Estoque
- Lista de quantidades, valor em estoque (pelo custo) e alerta de estoque baixo.
- **+ entrada** soma quantidade. **ajuste** informa a contagem real.
- Mostra as últimas movimentações.

### Caixa
- Abrir caixa com valor inicial. Com o caixa aberto: totais por forma de pagamento, **suprimento** (entrada de dinheiro), **sangria** (retirada) e **dinheiro esperado** na gaveta.
- **Fechar caixa:** informe o dinheiro contado. O sistema calcula a diferença e mostra o **comprovante de fechamento**, que pode ser impresso. Ele também fica no histórico de fechamentos, com botão "imprimir".

### Contas a pagar
- Cadastro com descrição, valor e vencimento. Mostra o total em aberto e o vencido. Botão **pagar** e **✕**.

### Relatórios
- **Período:** dia escolhido (com setas), últimos 7 dias, últimos 30 dias, este mês, tudo, ou **Turno de caixa** (o caixa atual ou um já fechado).
- **Horário:** campos "Do horário" e "Até o horário" (ex.: 10:00 até 15:00). Vale para cada dia do período. Funciona também atravessando a meia-noite. Não se aplica ao modo Turno de caixa.
- **Abas:** Resumo, Formas de pagamento, Vendas por dia (períodos longos), Mais vendidos, Vendas, Estoque baixo.
- **Aba Vendas:**
  - filtro **Mostrar só vendas pagas em** (dinheiro, Pix, débito, crédito ou voucher). Em venda mista, aparece só a parte paga naquela forma;
  - **Reimprimir** (recibo de uma venda) e **Cancelar** (devolve o estoque);
  - **Exportar .csv** (abre no Excel) respeitando período, horário e filtro.
- **Imprimir:** o botão imprime a aba aberta, já com o período, o horário e o filtro no cabeçalho.

---

## 4. Atalhos

| Tecla | Ação |
|---|---|
| F3 | Entrar no modo PDV |
| F1 | Voltar ao painel |
| F2 | Reimprimir a última venda (no PDV) |
| F4 | Finalizar venda (no PDV) |
| Enter | Adicionar o produto digitado/bipado |
| Esc | Fechar recibo ou janela de pagamento |

---

## 5. Impressão

O sistema usa a impressão do navegador. Os recibos são feitos para bobina de 80 mm (cerca de 32 caracteres). Na janela de impressão, escolha a impressora térmica e deixe as margens em "Nenhuma" ou "Mínimas". Para imprimir sem a janela a cada venda, abra o Chrome com `--kiosk-printing`.

---

## 6. Dados e Supabase

**Tabelas usadas:** `pdv_config`, `pdv_produtos`, `pdv_contas`, `pdv_eventos`, `pdv_vendas`.

**Funções (RPC):** `pdv_venda`, `pdv_cancela`, `pdv_estoque`.

- `pdv_venda` grava a venda inteira na coluna `dados` e baixa o estoque. Uma venda enviada duas vezes não é duplicada.
- Campos novos dentro de uma venda (como o desconto manual `dm`) são salvos sem mudar nada no Supabase.
- O estoque é atualizado pelo servidor, então dois acessos não se atropelam.
- O fechamento de caixa e a configuração ficam em `pdv_config` (id `principal`).

**Cópia de segurança das vendas:** Supabase > Table Editor > `pdv_vendas` > Export > CSV. Faça de vez em quando.

Se a leitura do Supabase falhar ao abrir, o sistema **não grava nada** por segurança, para não apagar dados do servidor por engano.

---

## 7. Atualizar o sistema

1. Substitua os arquivos na pasta da Vercel e faça o deploy.
2. Abra o sistema e recarregue com Ctrl+F5.

---

## 8. Lista de testes (depois de cada atualização)

- [ ] Entrar e ver os produtos.
- [ ] Vender com dinheiro e imprimir o recibo.
- [ ] Vender dividido (dinheiro + crédito) e conferir os totais por forma de pagamento.
- [ ] Vender com desconto manual de R$ 1,00. Recarregar a página e ver o desconto no relatório.
- [ ] Rodapé mostra "Salvo no Supabase".
- [ ] Reimprimir a última venda (F2).
- [ ] Relatório por horário, por turno e por forma de pagamento.
- [ ] Fechar o caixa e imprimir o fechamento.

---

## 9. Limitações conhecidas

- O sistema foi testado quanto à sintaxe e à lógica de cálculo, mas a impressão depende do navegador e da impressora da loja. Teste com a lista acima.
- Sem internet o sistema não funciona.
- Não há controle de vários usuários com permissões diferentes: quem entra tem acesso a tudo.
- Não emite nota fiscal. O recibo é "sem valor fiscal".
- Cancelar uma venda devolve o estoque, mas não altera os fechamentos de caixa já feitos.
