# Gabarito — Lista de Exercícios de Revisão (SGBD Games)

> **Disciplina:** Banco de Dados – SGBD Games | **Curso:** Técnico em Games – 1º Ano
>
> **Instituição:** Colégio Técnico Bento Quirino

---

## Bloco A — Questões Discursivas

**1. Risco de ausência de `NOT NULL` e `UNIQUE` no nome do jogador:**
Sem a restrição `NOT NULL`, o sistema permite a criação de personagens anônimos ou sem identificação (valores nulos), o que gera falhas na exibição da interface, placares e logs do servidor. Sem a restrição `UNIQUE`, dois ou mais jogadores podem registrar exatamente o mesmo nome (ex: dois jogadores chamados `Dash`), causando conflitos de autenticação no login, problemas no sistema de busca de amigos e ambiguidade no envio de recompensas ou ranking online.

**2. Diferença entre `PRIMARY KEY` e `FOREIGN KEY`:**
* **`PRIMARY KEY` (Chave Primária):** É o identificador único e obrigatório de cada registro dentro da própria tabela. Garante que cada linha seja exclusiva e nunca nula (ex: `id_heroi` na tabela `TB_HEROI`).
* **`FOREIGN KEY` (Chave Estrangeira):** É um campo em uma tabela filha que aponta para a chave primária de uma tabela pai. Sua função é estabelecer o relacionamento entre tabelas e garantir a integridade referencial, impedindo que sejam inseridos vínculos com IDs que não existem na tabela de origem.

**3. Importância da cláusula `CHECK` contra trapaças e erros humanos:**
A cláusula `CHECK` atua como uma regra de validação diretamente na camada do banco de dados, bloqueando qualquer inserção ou atualização que viole as regras de negócio do jogo, mesmo que alguém tente burlar o código do cliente (front-end).
* **Exemplo prático:** Em uma loja de itens ou sistema de pontuação, `CHECK (pontos >= 0)` impede que um jogador mal-intencionado envie um valor negativo (como `-500`) para inverter uma operação matemática de subtração e ganhar moedas ou pontos indevidamente.

**4. Conceito de "registro órfão" e solução com `FOREIGN KEY` + `ON DELETE CASCADE`:**
Um **registro órfão** ocorre quando uma linha em uma tabela filha (como um inventário ou histórico de coletas) continua apontando para um identificador pai (como um `id_heroi`) que já foi excluído do banco de dados. Isso gera inconsistência e travamentos ao carregar dados inexistentes. A `FOREIGN KEY` garante que todo vínculo pertença a um registro pai válido, enquanto o `ON DELETE CASCADE` instrui o SGBD a apagar automaticamente todos os registros dependentes na tabela filha assim que o registro pai for removido.

**5. Diferença entre `CHECK (coluna >= 0)` e `CHECK (coluna IN (...))`:**
* **`CHECK (coluna >= 0)`:** Realiza uma validação de **intervalo numérico**, garantindo que valores quantitativos não fiquem abaixo de um limite mínimo. Deve ser aplicado em atributos como pontos, moedas, preço de itens, quantidade no inventário ou pontos de vida (HP).
* **`CHECK (coluna IN ('Opção1', 'Opção2'))`:** Realiza uma validação de **domínio categórico (lista fechada)**, aceitando exclusivamente os textos pré-definidos. Deve ser aplicado em campos de classificação fixa do jogo, como classes de personagens, habilidades especiais, tipos de raridade de itens ou níveis de dificuldade.

---

## Bloco B — Questões Práticas (Scripts SQL)

### Questão 6 — O Protótipo Inicial: Tabela de Personagens (`TB_HEROI`)

```sql
CREATE TABLE TB_HEROI (
    id_heroi INT PRIMARY KEY,
    nome VARCHAR(50),
    habilidade VARCHAR(30)
);
```

### Questão 7 — O Protótipo Inicial: Tabela de Coletáveis (`TB_COLETAVEL`)

```sql
CREATE TABLE TB_COLETAVEL (
    id_coletavel INT PRIMARY KEY,
    nome VARCHAR(50),
    pontos INT
);
```

### Questão 8 — Refinamento: Obrigatoriedade e Unicidade

```sql
CREATE TABLE TB_HEROI (
    id_heroi INT PRIMARY KEY,
    nome VARCHAR(50) NOT NULL UNIQUE,
    habilidade VARCHAR(30) NOT NULL
);
```

### Questão 9 — Refinamento: Validação de Domínio

**Tabela `TB_COLETAVEL` refinada:**
```sql
CREATE TABLE TB_COLETAVEL (
    id_coletavel INT PRIMARY KEY,
    nome VARCHAR(50) NOT NULL UNIQUE,
    pontos INT NOT NULL CHECK (pontos >= 0)
);
```

**Tabela `TB_HEROI` refinada:**
```sql
CREATE TABLE TB_HEROI (
    id_heroi INT PRIMARY KEY,
    nome VARCHAR(50) NOT NULL UNIQUE,
    habilidade VARCHAR(30) NOT NULL CHECK (habilidade IN ('Pulo Duplo', 'Dash Aéreo', 'Escalada'))
);
```

### Questão 10 — Refinamento: Integridade Referencial

```sql
CREATE TABLE TB_FASE_COLETA (
    id_coleta INT PRIMARY KEY,
    id_heroi INT NOT NULL,
    id_coletavel INT NOT NULL,
    quantidade INT NOT NULL CHECK (quantidade > 0),
    FOREIGN KEY (id_heroi) REFERENCES TB_HEROI(id_heroi) ON DELETE CASCADE,
    FOREIGN KEY (id_coletavel) REFERENCES TB_COLETAVEL(id_coletavel) ON DELETE CASCADE
);
```