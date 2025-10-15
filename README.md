# 🛍️ Projeto EER – Sistema de E-Commerce  
Modelo conceitual de banco de dados voltado ao gerenciamento de um ambiente de comércio eletrônico.

## 💡 Visão Geral  
Este projeto apresenta o **modelo conceitual (EER – Enhanced Entity-Relationship)** de um sistema de **E-Commerce**, desenvolvido e refinado no **MySQL Workbench**.  
O foco foi **estruturar um modelo mais próximo da realidade do negócio**, incorporando regras, especializações e relacionamentos que representem com fidelidade as operações de uma loja virtual moderna.

---

## 🎯 Etapas de Refinamento  

### 👤 Clientes Pessoa Física e Jurídica  
- A entidade **Cliente** foi especializada em **Cliente_PF** e **Cliente_PJ**, garantindo diferenciação entre **pessoas físicas e jurídicas**.  
- Cada cliente pode se enquadrar **em apenas uma categoria**, respeitando a exclusividade entre os dois tipos.

### 💳 Formas de Pagamento  
- Criada a entidade **Pagamento**, permitindo o registro de **múltiplas opções de pagamento por cliente**.  
- Cada **Pedido** está vinculado a **um pagamento específico**, assegurando controle e rastreabilidade nas transações.  

### 🚚 Entrega de Pedidos  
- Implementada a entidade **Entrega**, conectada diretamente à entidade **Pedido**.  
- O relacionamento foi definido como **0..1**, representando que **nem todo pedido resulta em entrega** (como no caso de produtos digitais).  
- O campo **Pedido_idPedido** foi configurado como **nullable** e **UNIQUE**, impedindo a existência de mais de uma entrega para o mesmo pedido.  

---

## 🔎 Principais Destaques  
- **Modelagem de relacionamentos N:N** por meio de tabelas associativas (como *Produtos em Estoque*, *Produtos por Vendedor* e *Produto/Pedido*).  
- **Especialização de Cliente** garantida por relacionamentos **1:1**, mantendo consistência e integridade de dados.  
- **Controle de entrega** definido de forma que cada pedido possua **no máximo uma entrega**.  
- **Múltiplas formas de pagamento** associadas a um mesmo cliente, ampliando a flexibilidade do sistema.  

---

## ⚙️ Tecnologias Utilizadas  
- **MySQL Workbench** → criação e refino do modelo conceitual.  
- **MySQL** → implementação física, definição de chaves, relacionamentos e constraints.  

---

## 🗂️ Estrutura do Repositório  

📦 dio-ecommerce-projeto
┣ README.md
┣ diagrama_ecommerceimag.png # Diagrama EER exportado
┗ diagrama_ecommerce.mwb # Arquivo nativo do MySQL Workbench

---

## ✍️ Autoria  
Projeto desenvolvido por **Cauane Melo Mamede de Souza** 💻  
Criado como parte do processo de aprendizado e aprimoramento em **modelagem conceitual de bancos de dados**, com foco em **projetos aplicados ao contexto de e-commerce e sistemas de gestão**.
