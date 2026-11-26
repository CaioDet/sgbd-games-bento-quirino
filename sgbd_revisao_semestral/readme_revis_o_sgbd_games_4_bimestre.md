# 🎮 SGBD Games — Guia de Revisão e Lista de Exercícios (4º Bimestre)

> **Disciplina:** Banco de Dados – SGBD Games | **Curso:** Técnico em Games – 1º Ano
>
> **Instituição:** Colégio Técnico Bento Quirino

Este documento reúne o **fluxo de evolução e refinamento de tabelas SQL**, o **resumo técnico das queries** e a **lista completa de exercícios de revisão** em um único lugar para consulta rápida no GitHub.

---

## 🧩 Parte 1: Fluxo de Refinamento de Banco de Dados (Comandos e Queries)

O diagrama abaixo representa o ciclo de vida real da criação de tabelas para um jogo: começamos com um protótipo simples e aplicamos camadas de segurança (*constraints*) para impedir bugs, trapaças (*exploits*) e perda de integridade no servidor.

```mermaid
flowchart TD
    E1["<b>ETAPA 1: Protótipo Inicial (Estrutura Base)</b><br/><code>CREATE TABLE TB_JOGO (id INT PRIMARY KEY, nome VARCHAR(50));</code><br/><i>Explicação:</i> Cria a tabela e define a chave primária. Os dados entram livremente sem regras de negócio.<br/><b>Próxima Etapa:</b> Bloquear cadastros vazios e duplicados."] --> E2

    E2["<b>ETAPA 2: Obrigatoriedade e Unicidade</b><br/><code>nome VARCHAR(50) NOT NULL UNIQUE</code><br/><i>Explicação:</i> <b>NOT NULL</b> obriga o preenchimento do campo. <b>UNIQUE</b> impede nomes/logins repetidos no servidor.<br/><b>Próxima Etapa:</b> Impedir valores negativos ou fora do padrão."] --> E3

    E3["<b>ETAPA 3: Validação de Domínio (Intervalo Numérico)</b><br/><code>valor DECIMAL(10,2) CHECK (valor >= 0)</code><br/><i>Explicação:</i> <b>CHECK</b> valida regras matemáticas antes de gravar, evitando exploits de moedas ou pontos negativos.<br/><b>Próxima Etapa:</b> Restringir textos a categorias oficiais do jogo."] --> E4

    E4["<b>ETAPA 4: Validação de Domínio (Lista Permitida)</b><br/><code>tipo VARCHAR(20) CHECK (tipo IN ('A', 'B', 'C'))</code><br/><i>Explicação:</i> <b>CHECK (... IN ...)</b> aceita apenas valores pré-aprovados, evitando erros de digitação.<br/><b>Próxima Etapa:</b> Conectar tabelas sem gerar dados órfãos."] --> E5

    E5["<b>ETAPA 5: Integridade Referencial e Cascata</b><br/><code>FOREIGN KEY (id_pai) REFERENCES TB_PAI(id) ON DELETE CASCADE</code><br/><i>Explicação:</i> <b>FOREIGN KEY</b> vincula registros existentes. <b>ON DELETE CASCADE</b> apaga registros filhos automaticamente se o pai for excluído.<br/><b>Próxima Etapa:</b> Banco blindado e pronto para produção!"]
```

---

## 🔍 Parte 2: Mapa Resumo das Queries e Constraints

Utilize este diagrama e a tabela abaixo como cola rápida (*cheatsheet*) durante a resolução dos exercícios.

```mermaid
flowchart LR
    SQL["<b>Comandos DDL & Constraints</b>"] --> PK["<b>PRIMARY KEY</b><br/>Identificador único da linha.<br/>Não repete e não é nulo."]
    SQL --> NN["<b>NOT NULL</b><br/>Campo obrigatório.<br/>Bloqueia valores vazios."]
    SQL --> UQ["<b>UNIQUE</b><br/>Valor exclusivo na coluna.<br/>Bloqueia duplicidade."]
    SQL --> CK["<b>CHECK</b><br/>Regra de validação lógica.<br/>Ex: <code>pts >= 0</code> ou <code>IN (...)</code>"]
    SQL --> FK["<b>FOREIGN KEY + ON DELETE CASCADE</b><br/>Relaciona tabelas e limpa vínculos<br/>automaticamente ao deletar o pai."]
```

| Comando / Cláusula | Para que serve no Jogo? | Exemplo Prático em SQL |
| :--- | :--- | :--- |
| `CREATE TABLE` | Cria uma nova entidade (tabela) no banco de dados. | `CREATE TABLE TB_HEROI (...);` |
| `PRIMARY KEY` | Garante que cada registro tenha um ID único e intransferível. | `id_heroi INT PRIMARY KEY` |
| `NOT NULL` | Impede que um jogador ou item seja salvo sem informação essencial. | `nome VARCHAR(50) NOT NULL` |
| `UNIQUE` | Impede dois jogadores com o mesmo nickname ou e-mail. | `nome VARCHAR(50) UNIQUE` |
| `CHECK (condição)` | Valida limites numéricos ou listas fechadas de classes/habilidades. | `CHECK (pontos >= 0)` |
| `FOREIGN KEY` | Liga uma tabela filha à tabela pai, impedindo IDs inexistentes. | `FOREIGN KEY (id_heroi) REFERENCES TB_HEROI(id_heroi)` |
| `ON DELETE CASCADE` | Se o jogador apagar a conta, seu inventário/progresso some junto sem travar o banco. | `... REFERENCES TB_HEROI(id_heroi) ON DELETE CASCADE` |

---

## 📝 Parte 3: Lista de Exercícios de Revisão (Jogo de Plataforma)

```mermaid
flowchart TD
    CEN["<b>CENÁRIO: Estúdio Pixel Jump — Jogo 'Cyber Hop' (Plataforma 2D)</b><br/><b>Protagonistas:</b> Dash, Luna, Bolt | <b>Habilidades:</b> Pulo Duplo, Dash Aéreo, Escalada<br/><b>Coletáveis:</b> Moeda Dourada, Botas Turbo, Escudo de Energia"] --> BA
    CEN --> BB
    BA["<b>BLOCO A: Questões Discursivas (1 a 5)</b><br/>Foco: Explicação teórica, riscos de servidor,<br/>segurança contra exploits e integridade."]
    BB["<b>BLOCO B: Questões Práticas SQL (6 a 10)</b><br/>Foco: Criação de tabelas e refinamento<br/>progressivo passo a passo."]
```

### 📖 Contexto do Projeto (*Cyber Hop*)

Você foi contratado como **Desenvolvedor de Banco de Dados** pelo estúdio **Pixel Jump** para estruturar a persistência de dados de um novo jogo de plataforma 2D chamado ***Cyber Hop***.

* **Dados obrigatórios dos Personagens Jogáveis:** O jogo contará com 3 protagonistas iniciais: `Dash`, `Luna` e `Bolt`. As 3 habilidades especiais permitidas no jogo são: `Pulo Duplo`, `Dash Aéreo` e `Escalada`.
* **Dados obrigatórios dos Coletáveis:** O jogo possuirá 3 tipos de coletáveis nas fases: `Moeda Dourada`, `Botas Turbo` e `Escudo de Energia`, cada um com sua pontuação base.

---

### 🧠 Bloco A — Questões Discursivas (Conceitos)

> *Responda explicando com suas palavras o funcionamento técnico e o impacto no jogo.*

**1.** Explique qual é o risco para o servidor de um jogo quando uma tabela de personagens é criada sem as restrições `NOT NULL` e `UNIQUE` na coluna de nome do jogador.

**2.** Diferencie conceitualmente o papel da chave primária (`PRIMARY KEY`) e da chave estrangeira (`FOREIGN KEY`) na organização das tabelas de um jogo.

**3.** Por que a cláusula `CHECK` é considerada uma camada essencial de defesa contra *exploits* (trapaças) e erros humanos em sistemas de pontuação ou lojas de jogos? Dê um exemplo prático.

**4.** O que significa o termo **"registro órfão"** em um banco de dados relacional e como a combinação `FOREIGN KEY` + `ON DELETE CASCADE` resolve esse problema quando um personagem é deletado?

**5.** Qual a diferença prática entre aplicar `CHECK (coluna >= 0)` e `CHECK (coluna IN ('Opção1', 'Opção2'))`? Em quais situações de um jogo de plataforma cada uma deve ser utilizada?

---

### 💻 Bloco B — Questões Práticas (Elaboração e Refinamento SQL)

> *Escreva os comandos SQL completos seguindo a evolução etapa por etapa.*

#### **Questão 6 — O Protótipo Inicial: Tabela de Personagens (`TB_HEROI`)**
Para iniciar o projeto *Cyber Hop*, a equipe precisa registrar os protagonistas do jogo. Crie a tabela básica chamada `TB_HEROI` contendo um identificador único (`id_heroi`), o nome do personagem (`nome`) e a sua habilidade especial (`habilidade`).
* **Requisito:** Estruture a tabela de forma livre nesta etapa inicial para suportar os 3 personagens (`Dash`, `Luna`, `Bolt`) e as 3 habilidades (`Pulo Duplo`, `Dash Aéreo`, `Escalada`).

#### **Questão 7 — O Protótipo Inicial: Tabela de Coletáveis (`TB_COLETAVEL`)**
Agora, o estúdio precisa estruturar os itens coletáveis espalhados pelas fases. Crie uma segunda tabela chamada `TB_COLETAVEL` para armazenar o identificador do coletável (`id_coletavel`), o nome do coletável (`nome`) e o seu valor em pontos (`pontos`).
* **Requisito:** Contemple a estrutura para armazenar os coletáveis `Moeda Dourada`, `Botas Turbo` e `Escudo de Energia`.

#### **Questão 8 — Refinamento: Obrigatoriedade e Unicidade**
* **Problema relatado no teste:** Durante os testes alfa de *Cyber Hop*, alguns testadores salvaram personagens sem nome (valores nulos) e registraram dois jogadores com o nome `Dash`, gerando conflito no ranking online.
* **O que fazer:** Refine a estrutura da tabela `TB_HEROI` aplicando obrigatoriedade de preenchimento (`NOT NULL`) nos campos essenciais e garantindo que o nome do personagem seja exclusivo (`UNIQUE`). Reescreva a instrução `CREATE TABLE TB_HEROI` corrigida.

#### **Questão 9 — Refinamento: Validação de Domínio**
* **Problema relatado no teste:** Um testador conseguiu cadastrar um coletável com pontuação negativa (`-250`), fazendo o jogador perder pontos ao coletar itens. Além disso, habilidades inexistentes foram digitadas com erros ortográficos (ex: `'Pulo Duplo'` escrito errado).
* **O que fazer:** Refine as tabelas aplicando validação de domínio (`CHECK`) e reescreva os comandos `CREATE TABLE`:
  1. Em `TB_COLETAVEL`, garanta que a coluna `pontos` nunca seja menor que zero (`>= 0`).
  2. Em `TB_HEROI`, garanta que a coluna `habilidade` aceite restritivamente apenas os valores válidos: `'Pulo Duplo'`, `'Dash Aéreo'` ou `'Escalada'`.

#### **Questão 10 — Refinamento: Integridade Referencial**
* **Problema relatado no teste:** O estúdio decidiu criar uma tabela associativa chamada `TB_FASE_COLETA` para registrar quais coletáveis cada herói pegou na fase (com as colunas `id_coleta`, `id_heroi`, `id_coletavel` e `quantidade`). Porém, o sistema permitiu vincular coletas a heróis que já haviam sido excluídos do banco, criando registros órfãos que travam a tela de resultados.
* **O que fazer:** Escreva o comando `CREATE TABLE TB_FASE_COLETA` aplicando Integridade Referencial por meio de Chave Estrangeira (`FOREIGN KEY`) para conectar corretamente `TB_HEROI` e `TB_COLETAVEL`, utilizando o mecanismo de proteção contra exclusão órfã (`ON DELETE CASCADE`).