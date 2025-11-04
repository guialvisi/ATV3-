# 🚀 FlexOrder – Padrões de Projeto (Strategy, Decorator e Facade)

## 📖 Descrição

O **FlexOrder** é uma refatoração de um sistema monolítico de processamento de pedidos, originalmente implementado na classe `SistemaPedidoAntigo`.
O objetivo foi **melhorar a coesão**, **reduzir o acoplamento** e aplicar os princípios **SOLID** — principalmente o **SRP (Single Responsibility Principle)** e o **OCP (Open/Closed Principle)** — através da utilização dos padrões de projeto **Strategy**, **Decorator** e **Facade**.

---

## 🎯 Objetivos da Refatoração

* Corrigir problemas do sistema legado, que concentrava muitas responsabilidades em uma única classe.
* Permitir a extensão de funcionalidades sem modificar código existente (**OCP**).
* Melhorar a manutenibilidade e a legibilidade do sistema.
* Aplicar boas práticas de **Design Patterns** para separar claramente responsabilidades.

---

## 🧩 Padrões Utilizados

### 🧠 Strategy (Estratégia)

**Problema resolvido:**
A rigidez no código de pagamento e cálculo de frete, que exigia `if/elif` para cada novo método.

**Solução:**
Cada tipo de **pagamento** (`PagamentoPix`, `PagamentoCartao`) e **frete** (`FreteNormal`, `FreteExpresso`) foi isolado em sua própria classe, implementando interfaces comuns (`EstrategiaPagamento` e `EstrategiaFrete`).
O comportamento pode ser **trocado dinamicamente** em tempo de execução, sem alterar o código principal do sistema.

---

### 🎁 Decorator (Decorador)

**Problema resolvido:**
As regras de **desconto** e **taxas adicionais** estavam fixas no código do pedido, violando o princípio aberto/fechado.

**Solução:**
Criação de decorators como `DescontoPix` e `TaxaEmbalagemPresente`, que envolvem o pedido e alteram o cálculo do valor total de forma dinâmica.
Novas regras podem ser adicionadas apenas criando novos decorators, **sem modificar** a classe `Pedido`.

---

### 🏗️ Facade (Fachada)

**Problema resolvido:**
O método `finalizar_compra()` era complexo e misturava lógica de pagamento, estoque e nota fiscal.

**Solução:**
A classe `CheckoutFacade` coordena todas as etapas do processo de checkout:

1. Reserva de estoque
2. Cálculo do frete
3. Pagamento
4. Geração da nota fiscal
5. Agendamento de envio

O cliente do sistema agora chama **apenas um método** (`concluir_transacao(pedido)`) para executar o checkout completo.

---

## ⚙️ Estrutura do Projeto

```
FlexOrder-DesignPatterns/
├─ decorators/
│  ├─ desconto_pix.py
│  ├─ taxa_embalagem_presente.py
│  └─ base_pedido.py
├─ estrategias/
│  ├─ estrategia_pagamento.py
│  ├─ pagamento_pix.py
│  ├─ pagamento_credito.py
│  ├─ estrategia_frete.py
│  ├─ frete_normal.py
│  └─ frete_expresso.py
├─ facade/
│  ├─ checkout_facade.py
│  ├─ gerador_nota_fiscal.py
│  └─ sistema_estoque.py
├─ main/
│  └─ main.py
└─ README.md
```

---

## 🧪 Como Executar o Projeto

1. Certifique-se de ter o **Python 3.8+** instalado.
2. Clone o repositório:

   ```bash
   git clone https://github.com/SEU-USUARIO/FlexOrder-DesignPatterns.git
   cd FlexOrder-DesignPatterns
   ```
3. Execute o script principal:

   ```bash
   python main/main.py
   ```

O console exibirá um resumo completo do checkout, incluindo pagamento, nota fiscal e informações de envio.

---

## 💡 Benefícios da Refatoração

| Problema do Sistema Legado                   | Solução Aplicada                                | Padrão        |
| -------------------------------------------- | ----------------------------------------------- | ------------- |
| Código rígido e difícil de estender          | Estratégias de pagamento e frete independentes  | **Strategy**  |
| Novas regras exigiam edição direta do código | Regras adicionadas dinamicamente via decorators | **Decorator** |
| Método `finalizar_compra()` muito acoplado   | Fachada simplificou e isolou subsistemas        | **Facade**    |

---

## 🧭 Conclusão

A refatoração do **FlexOrder** demonstra na prática como a aplicação combinada dos padrões **Strategy**, **Decorator** e **Facade** melhora drasticamente:

* A **organização** do código,
* A **extensibilidade** do sistema,
* E o **cumprimento dos princípios SOLID**.

O resultado é um sistema de checkout modular, flexível e de fácil manutenção — pronto para evoluir com novas estratégias, descontos e integrações sem quebrar o código existente.
