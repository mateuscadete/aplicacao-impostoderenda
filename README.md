<div align="center">

# 🦁 Lion Inform System — Organizador para a Declaração de Imposto de Renda

**Agregador de dados em Excel para reunir, validar e conferir as informações essenciais da sua declaração de IR em um só lugar.**

![Excel](https://img.shields.io/badge/feito%20em-Excel-217346?logo=microsoftexcel&logoColor=white)
![Valida%C3%A7%C3%A3o](https://img.shields.io/badge/valida%C3%A7%C3%A3o-de%20dados-C037EE)
![Tabela din%C3%A2mica](https://img.shields.io/badge/tabela-din%C3%A2mica-EE37BF)

<!-- Substitua pelo print da planilha: -->
![Aba Titular](docs/titular.png)
![Aba Informes](docs/informes.png)
![Aba Notas](docs/notas.png)

</div>

---

## 📑 Sumário

- [Sobre o projeto](#-sobre-o-projeto)
- [O que a aplicação faz](#-o-que-a-aplicação-faz)
- [Estrutura da planilha](#-estrutura-da-planilha)
- [Como usar](#-como-usar)
- [Recursos do Excel utilizados](#-recursos-do-excel-utilizados)
- [Identidade visual](#-identidade-visual)
- [Dados de exemplo](#-dados-de-exemplo)
- [Avisos e limitações](#-avisos-e-limitações)
- [Contato](#-contato)

---

## 💡 Sobre o projeto

Na hora de declarar o Imposto de Renda, as informações costumam estar espalhadas: dados pessoais num lugar, informes dos bancos em outro, holerites e notas em pastas diferentes.

Este projeto é uma **ferramenta construída inteiramente no Excel** que funciona como um **agregador de dados**: o usuário registra suas informações de forma organizada e **validada**, navega entre as etapas por **menus clicáveis** e acompanha os totais e gráficos sem sair da planilha. A proposta é ter uma solução robusta por dentro e **amigável e prática** por fora.

> 🔎 A planilha **organiza** as informações para a declaração. Ela não calcula imposto nem substitui o programa oficial da Receita Federal.

---

## 🎯 O que a aplicação faz

### 1️⃣ Dados do titular
Cadastro dos dados da pessoa física que vai declarar:

- Nome, CPF, data de nascimento e título de eleitor
- Cônjuge
- Endereço (rua, rua abreviada e CEP)
- Telefone, celular e e-mail (o e-mail é um **link clicável** que abre o programa de e-mail)
- Três perguntas de **Sim/Não** com lista suspensa:
  - Houve alterações da entrega anterior?
  - Dependente
  - Residente do exterior

### 2️⃣ Informes de rendimentos bancários
Registro de até **3 bancos**, cada um com:

- **Banco**, escolhido em uma **lista suspensa** com 50 instituições (código + nome)
- **Valor atual**
- **Anexo**, onde se registra o nome do arquivo do informe (ex.: `BANCOX.PDF`)

A aba calcula o **total** dos três bancos e exibe um **gráfico de colunas** com o valor de cada um.

### 3️⃣ Notas bancárias ou extrato de holerites
Tabela com todas as **entradas de receita, mês a mês**:

- **Data**
- **Categoria**, em lista suspensa: *Holerite*, *CNPJ* ou *Freelance*
- **Valor**

A tabela tem **linha de total** que acompanha os filtros aplicados.

### 4️⃣ Tabela dinâmica
Resume as entradas da aba Notas: **soma dos valores por mês e por categoria**, acompanhada de um **gráfico de colunas**.

### 5️⃣ Auxiliar
Base de apoio com a **lista de bancos** que alimenta a lista suspensa da aba Informes. A lista é **dinâmica**, então novos bancos adicionados ao final aparecem automaticamente nas opções.

---

## 🗂️ Estrutura da planilha

```mermaid
flowchart LR
    A[TITULAR<br/>dados pessoais] --> B[INFORMES<br/>bancos e saldos]
    B --> C[NOTAS<br/>entradas mês a mês]
    C -.alimenta.-> D[TABELA DINÂMICA<br/>resumo por mês e categoria]
    E[Auxiliar<br/>lista de bancos] -.alimenta.-> B
```

| Aba | Função | Destaques |
|-----|--------|-----------|
| **TITULAR** | Dados da pessoa física | Listas Sim/Não · link de e-mail |
| **INFORMES** | Saldos/rendimentos por banco | Lista dinâmica de bancos · total · gráfico |
| **NOTAS** | Entradas de receita | Tabela estruturada · lista de categorias · total |
| **TABELA DINÂMICA** | Resumo das entradas | Soma por mês × categoria · gráfico |
| **Auxiliar** | Lista de bancos | Base da validação da aba INFORMES |

### 🧭 Menu de navegação
Um **painel lateral** presente nas abas TITULAR, INFORMES e NOTAS permite:

- Ir direto para qualquer etapa pelos botões **TITULAR**, **INFORMES** e **NOTAS**
- Avançar e voltar com os botões **PRÓXIMO →** e **← ANTERIOR**
- Abrir o perfil do autor no LinkedIn pelo ícone do painel

---

## 🚀 Como usar

1. **TITULAR:** preencha os dados pessoais. Nas perguntas de Sim/Não, escolha a opção na lista.
2. **INFORMES:** para cada banco, escolha a instituição na lista, informe o valor atual e registre o nome do arquivo do informe. O total e o gráfico se atualizam sozinhos.
3. **NOTAS:** lance cada entrada de receita com data, categoria (Holerite, CNPJ ou Freelance) e valor.
4. **TABELA DINÂMICA:** consulte o resumo por mês e categoria. Depois de novos lançamentos em NOTAS, atualize-a em **Dados → Atualizar tudo**.
5. Use o **menu lateral** para navegar entre as etapas.

> ℹ️ As abas **INFORMES**, **NOTAS**, **TABELA DINÂMICA** e **Auxiliar** têm **proteção contra edição acidental**, para preservar as fórmulas, as listas e o layout.

---

## 🛠️ Recursos do Excel utilizados

| Recurso | Onde é usado |
|---------|--------------|
| **Validação de dados (lista)** | Sim/Não no Titular · Banco nos Informes · Categoria nas Notas |
| **Lista suspensa dinâmica** (`DESLOC` + `CONT.VALORES`) | Lista de bancos que cresce conforme a aba Auxiliar |
| **Mensagem de erro personalizada** | *"Banco não encontrado — Informe um Banco da lista"* |
| **Tabela estruturada** | Entradas de receita (`Tabela3`) |
| **Função `SOMA`** | Total dos informes bancários |
| **Função `SUBTOTAL`** | Total da tabela de notas, respeitando filtros |
| **Tabela dinâmica** | Resumo por mês e categoria, ligada à tabela de notas |
| **Gráficos de colunas** | Valor por banco · Entradas por mês e categoria |
| **Hiperlinks** | Navegação entre abas · e-mail · LinkedIn |
| **Formas e imagens com link** | Menu lateral, botões e logo |
| **Proteção de planilha** | Abas de cálculo, resumo e apoio |

---

## 🎨 Identidade visual

| Elemento | Detalhe |
|----------|---------|
| **Marca** | *Lion Inform System*, com logo de leão em contorno degradê |
| **Painel lateral** | Fundo escuro com botões de navegação e destaque para a aba ativa |
| **Paleta** | Fundo `#0E1317` · degradê rosa e roxo `#EE37BF` → `#C037EE` |
| **Tipografia** | Segoe UI (e Segoe UI Light) |
| **Layout** | Sem linhas de grade, com títulos numerados e instruções curtas em cada etapa |

---

## 🧪 Dados de exemplo

Todos os dados que acompanham a planilha são **fictícios**, criados só para demonstração (nome, CPF, endereço, bancos, valores e lançamentos). **Substitua-os pelos seus antes de usar.**

Com os dados de exemplo, a planilha mostra:

| Indicador | Resultado |
|-----------|----------:|
| Total dos 3 bancos (INFORMES) | R$ 2.050.000,00 |
| Total das entradas (NOTAS, 24 lançamentos) | R$ 72.276,00 |
| ↳ Holerite | R$ 42.153,00 |
| ↳ CNPJ | R$ 21.097,00 |
| ↳ Freelance | R$ 9.026,00 |

---

## ⚠️ Avisos e limitações

- A ferramenta **organiza** os dados. **Não calcula o imposto devido**, **não transmite a declaração** e **não substitui** o programa oficial da Receita Federal.
- As **validações** do projeto são listas suspensas (Sim/Não, banco e categoria). Campos como CPF, CEP, telefone e e-mail são de preenchimento livre, então confira esses dados ao digitar.
- O campo **Anexo** registra o **nome** do arquivo. Ele não abre nem guarda o documento.
- A **tabela dinâmica não atualiza sozinha**: use **Dados → Atualizar tudo** depois de novos lançamentos.
- A planilha guarda **dados pessoais e financeiros**. Mantenha o arquivo em local seguro e **nunca publique a versão preenchida com dados reais**.

---

## 📬 Contato

Gostou da ferramenta? **Deixe uma ⭐ no repositório!**

Quer trocar uma ideia ou fazer networking?

🔗 **[linkedin.com/in/mateuscadete](https://www.linkedin.com/in/mateuscadete/)**

---

<div align="center">
Feito com 💜 por Mateus Cadete
</div>
