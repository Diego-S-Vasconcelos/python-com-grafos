# Definição da ontologia - renderização estática

Renderização célula a célula de [`00_definicao_ontologia.ipynb`](00_definicao_ontologia.ipynb). Cada seção corresponde a uma célula; os outputs abaixo são os resultados salvos no notebook.

| Metadado | Valor |
| --- | --- |
| Formato do notebook | nbformat 4.5 |
| Kernel | .venv (3.12.3) (python3) |
| Linguagem | python 3.12.3 |

## Célula 01 - Markdown

ID da célula: `185ae401`.

# Definição da ontologia

## Objetivo

Este notebook inicia a representação dos conteúdos da linguagem Python como um grafo direcionado.

Nesta etapa, serão definidos:

- os tipos de nós;
- os tipos de relações;
- a estrutura inicial dos registros;
- as primeiras regras de validação;
- o formato necessário para futura exportação ao Gephi.

## Conceito inicial

Um grafo direcionado será representado por:

- **nós**, que representam entidades ou conceitos;
- **arestas**, que representam relações direcionadas entre os nós.

Uma relação será lida da seguinte forma:

> nó de origem → relação → nó de destino

Exemplo:

> classe → possui → método

## Célula 02 - Código

ID da célula: `f9b0d10b`.
Execução: `1`.

```python
# ============================================================
# PROJETO: PYTHON COM GRAFOS
# NOTEBOOK: 00_definicao_ontologia
# CELULA: 02
# OBJETIVO: Definir os tipos de nós permitidos
# ============================================================

TIPOS_DE_NO = [
    "conceito",
    "palavra-chave",
    "função",
    "classe",
    "objeto",
    "método",
    "atributo",
    "parâmetro",
    "tipo de dado",
    "operador",
    "estrutura de controle",
    "módulo",
    "exceção",
    "exemplo",
    "fonte documental",
]

print("Tipos de nós definidos:")
print()

for tipo in TIPOS_DE_NO:
    print(f"- {tipo}")
```

### Saída 1 - stdout

```text
Tipos de nós definidos:

- conceito
- palavra-chave
- função
- classe
- objeto
- método
- atributo
- parâmetro
- tipo de dado
- operador
- estrutura de controle
- módulo
- exceção
- exemplo
- fonte documental
```

## Célula 03 - Código

ID da célula: `44bdf4d7`.
Execução: `2`.

```python
# ============================================================
# PROJETO: PYTHON COM GRAFOS
# NOTEBOOK: 00_definicao_ontologia
# CELULA: 03
# OBJETIVO: Definir os tipos de relações permitidos
# ============================================================

TIPOS_DE_RELACAO = [
    "é um",
    "possui",
    "define",
    "recebe",
    "retorna",
    "cria",
    "referencia",
    "inicializa",
    "modifica",
    "utiliza",
    "itera sobre",
    "depende de",
    "é pré-requisito de",
    "pode gerar erro",
    "é exemplo de",
    "é documentado em",
    "pertence a",
    "contrasta com",
]

print("Tipos de relações definidos:")
print()

for relacao in TIPOS_DE_RELACAO:
    print(f"- {relacao}")
```

### Saída 1 - stdout

```text
Tipos de relações definidos:

- é um
- possui
- define
- recebe
- retorna
- cria
- referencia
- inicializa
- modifica
- utiliza
- itera sobre
- depende de
- é pré-requisito de
- pode gerar erro
- é exemplo de
- é documentado em
- pertence a
- contrasta com
```

## Célula 04 - Código

ID da célula: `8beac3bd`.
Execução: `3`.

```python
# ============================================================
# PROJETO: PYTHON COM GRAFOS
# NOTEBOOK: 00_definicao_ontologia
# CELULA: 04
# OBJETIVO: Validar os tipos de nós e de relações
# ============================================================

quantidade_tipos_no = len(TIPOS_DE_NO)
quantidade_tipos_relacao = len(TIPOS_DE_RELACAO)

tipos_no_repetidos = quantidade_tipos_no != len(set(TIPOS_DE_NO))
tipos_relacao_repetidos = (
    quantidade_tipos_relacao != len(set(TIPOS_DE_RELACAO))
)

tipos_no_vazios = "" in TIPOS_DE_NO
tipos_relacao_vazios = "" in TIPOS_DE_RELACAO

print(f"Quantidade de tipos de nós: {quantidade_tipos_no}")
print(f"Quantidade de tipos de relações: {quantidade_tipos_relacao}")
print(f"Existem tipos de nós repetidos? {tipos_no_repetidos}")
print(f"Existem relações repetidas? {tipos_relacao_repetidos}")
print(f"Existem tipos de nós vazios? {tipos_no_vazios}")
print(f"Existem relações vazias? {tipos_relacao_vazios}")
```

### Saída 1 - stdout

```text
Quantidade de tipos de nós: 15
Quantidade de tipos de relações: 18
Existem tipos de nós repetidos? False
Existem relações repetidas? False
Existem tipos de nós vazios? False
Existem relações vazias? False
```

## Célula 05 - Markdown

ID da célula: `6ef8fcb7`.

## Estrutura inicial dos nós

Cada nó será representado inicialmente por um dicionário Python com os seguintes campos:

- `id`: identificador único do nó;
- `label`: nome que será exibido no Gephi;
- `tipo`: categoria do nó;
- `descricao`: explicação resumida;
- `fonte_url`: endereço da fonte documental;
- `versao_python`: versão do Python associada ao conteúdo;
- `status`: situação da validação do nó.

O primeiro nó representará o conceito de função.

## Célula 06 - Código

ID da célula: `5cea976f`.
Execução: `4`.

```python
# ============================================================
# PROJETO: PYTHON COM GRAFOS
# NOTEBOOK: 00_definicao_ontologia
# CELULA: 06
# OBJETIVO: Criar o primeiro nó da ontologia
# ============================================================

no_funcao = {
    "id": "CONC_FUNCAO",
    "label": "Função",
    "tipo": "conceito",
    "descricao": "Bloco de código reutilizável que executa uma tarefa.",
    "fonte_url": "https://docs.python.org/pt-br/3/tutorial/controlflow.html#defining-functions",
    "versao_python": "3.12",
    "status": "em validação",
}

print("Primeiro nó criado:")
print()

for campo, valor in no_funcao.items():
    print(f"{campo}: {valor}")
```

### Saída 1 - stdout

```text
Primeiro nó criado:

id: CONC_FUNCAO
label: Função
tipo: conceito
descricao: Bloco de código reutilizável que executa uma tarefa.
fonte_url: https://docs.python.org/pt-br/3/tutorial/controlflow.html#defining-functions
versao_python: 3.12
status: em validação
```

## Célula 07 - Código

ID da célula: `b24a8ace`.
Execução: `5`.

```python
# ============================================================
# PROJETO: PYTHON COM GRAFOS
# NOTEBOOK: 00_definicao_ontologia
# CELULA: 07
# OBJETIVO: Validar a estrutura do primeiro nó
# ============================================================

CAMPOS_OBRIGATORIOS_NO = [
    "id",
    "label",
    "tipo",
    "descricao",
    "fonte_url",
    "versao_python",
    "status",
]

campos_ausentes = []

for campo in CAMPOS_OBRIGATORIOS_NO:
    if campo not in no_funcao:
        campos_ausentes.append(campo)

tipo_valido = no_funcao["tipo"] in TIPOS_DE_NO
id_preenchido = no_funcao["id"] != ""
label_preenchido = no_funcao["label"] != ""

print(f"Campos ausentes: {campos_ausentes}")
print(f"Tipo de nó válido? {tipo_valido}")
print(f"ID preenchido? {id_preenchido}")
print(f"Label preenchido? {label_preenchido}")
```

### Saída 1 - stdout

```text
Campos ausentes: []
Tipo de nó válido? True
ID preenchido? True
Label preenchido? True
```

## Célula 08 - Código

ID da célula: `bc0ab584`.
Execução: `6`.

```python
# ============================================================
# PROJETO: PYTHON COM GRAFOS
# NOTEBOOK: 00_definicao_ontologia
# CELULA: 08
# OBJETIVO: Criar uma função para validar qualquer nó
# ============================================================

def validar_no(no):
    campos_ausentes = []

    for campo in CAMPOS_OBRIGATORIOS_NO:
        if campo not in no:
            campos_ausentes.append(campo)

    if campos_ausentes:
        return False, f"Campos ausentes: {campos_ausentes}"

    if no["tipo"] not in TIPOS_DE_NO:
        return False, f"Tipo de nó inválido: {no['tipo']}"

    if no["id"] == "":
        return False, "O ID do nó está vazio."

    if no["label"] == "":
        return False, "O label do nó está vazio."

    return True, "Nó válido."


no_valido, mensagem = validar_no(no_funcao)

print(f"Nó válido? {no_valido}")
print(f"Resultado: {mensagem}")
```

### Saída 1 - stdout

```text
Nó válido? True
Resultado: Nó válido.
```

## Célula 09 - Código

ID da célula: `12ec8eb9`.
Execução: `7`.

```python
# ============================================================
# PROJETO: PYTHON COM GRAFOS
# NOTEBOOK: 00_definicao_ontologia
# CELULA: 09
# OBJETIVO: Testar a validação com um nó inválido
# ============================================================

no_invalido = {
    "id": "KW_DEF",
    "label": "def",
    "tipo": "comando",
    "descricao": "Palavra-chave usada na definição de funções.",
    "fonte_url": "https://docs.python.org/pt-br/3/reference/compound_stmts.html#function-definitions",
    "versao_python": "3.12",
    "status": "em validação",
}

no_valido, mensagem = validar_no(no_invalido)

print(f"Nó válido? {no_valido}")
print(f"Resultado: {mensagem}")
```

### Saída 1 - stdout

```text
Nó válido? False
Resultado: Tipo de nó inválido: comando
```

## Célula 10 - Código

ID da célula: `be6bd424`.
Execução: `8`.

```python
# ============================================================
# PROJETO: PYTHON COM GRAFOS
# NOTEBOOK: 00_definicao_ontologia
# CELULA: 10
# OBJETIVO: Corrigir e validar o nó da palavra-chave def
# ============================================================

no_invalido["tipo"] = "palavra-chave"

no_valido, mensagem = validar_no(no_invalido)

print(f"Tipo corrigido: {no_invalido['tipo']}")
print(f"Nó válido? {no_valido}")
print(f"Resultado: {mensagem}")
```

### Saída 1 - stdout

```text
Tipo corrigido: palavra-chave
Nó válido? True
Resultado: Nó válido.
```

## Célula 11 - Código

ID da célula: `495d2c5a`.
Execução: `9`.

```python
# ============================================================
# PROJETO: PYTHON COM GRAFOS
# NOTEBOOK: 00_definicao_ontologia
# CELULA: 11
# OBJETIVO: Reunir os primeiros nós em uma lista
# ============================================================

no_def = no_invalido

nos = [
    no_funcao,
    no_def,
]

print(f"Quantidade de nós cadastrados: {len(nos)}")
print()

for no in nos:
    print(f"{no['id']} | {no['label']} | {no['tipo']}")
```

### Saída 1 - stdout

```text
Quantidade de nós cadastrados: 2

CONC_FUNCAO | Função | conceito
KW_DEF | def | palavra-chave
```

## Célula 12 - Código

ID da célula: `61486327`.
Execução: `10`.

```python
# ============================================================
# PROJETO: PYTHON COM GRAFOS
# NOTEBOOK: 00_definicao_ontologia
# CELULA: 12
# OBJETIVO: Validar todos os nós e identificar IDs repetidos
# ============================================================

todos_nos_validos = True
ids = []

for no in nos:
    no_valido, mensagem = validar_no(no)

    print(f"{no['id']}: {mensagem}")

    if no_valido == False:
        todos_nos_validos = False

    ids.append(no["id"])

existem_ids_repetidos = len(ids) != len(set(ids))

print()
print(f"Todos os nós são válidos? {todos_nos_validos}")
print(f"Existem IDs repetidos? {existem_ids_repetidos}")
```

### Saída 1 - stdout

```text
CONC_FUNCAO: Nó válido.
KW_DEF: Nó válido.

Todos os nós são válidos? True
Existem IDs repetidos? False
```

## Célula 13 - Markdown

ID da célula: `c20d1815`.

## Estrutura inicial das arestas

Cada aresta será representada por um dicionário Python com os seguintes campos:

- `origem`: identificador do nó de origem;
- `destino`: identificador do nó de destino;
- `relacao`: tipo da relação;
- `descricao`: justificativa resumida da relação;
- `fonte_url`: endereço da fonte documental;
- `status`: situação da validação da aresta.

A primeira aresta representará a relação:

> def → define → função

## Célula 14 - Código

ID da célula: `4ff4ca51`.
Execução: `11`.

```python
# ============================================================
# PROJETO: PYTHON COM GRAFOS
# NOTEBOOK: 00_definicao_ontologia
# CELULA: 14
# OBJETIVO: Criar a primeira aresta da ontologia
# ============================================================

aresta_def_funcao = {
    "origem": "KW_DEF",
    "destino": "CONC_FUNCAO",
    "relacao": "define",
    "descricao": "A palavra-chave def inicia a definição de uma função.",
    "fonte_url": "https://docs.python.org/pt-br/3/reference/compound_stmts.html#function-definitions",
    "status": "em validação",
}

print("Primeira aresta criada:")
print()

for campo, valor in aresta_def_funcao.items():
    print(f"{campo}: {valor}")
```

### Saída 1 - stdout

```text
Primeira aresta criada:

origem: KW_DEF
destino: CONC_FUNCAO
relacao: define
descricao: A palavra-chave def inicia a definição de uma função.
fonte_url: https://docs.python.org/pt-br/3/reference/compound_stmts.html#function-definitions
status: em validação
```

## Célula 15 - Código

ID da célula: `b9e0eb67`.
Execução: `12`.

```python
# ============================================================
# PROJETO: PYTHON COM GRAFOS
# NOTEBOOK: 00_definicao_ontologia
# CELULA: 15
# OBJETIVO: Criar uma função para validar arestas
# ============================================================

CAMPOS_OBRIGATORIOS_ARESTA = [
    "origem",
    "destino",
    "relacao",
    "descricao",
    "fonte_url",
    "status",
]


def validar_aresta(aresta, lista_nos):
    campos_ausentes = []

    for campo in CAMPOS_OBRIGATORIOS_ARESTA:
        if campo not in aresta:
            campos_ausentes.append(campo)

    if campos_ausentes:
        return False, f"Campos ausentes: {campos_ausentes}"

    if aresta["relacao"] not in TIPOS_DE_RELACAO:
        return False, f"Tipo de relação inválido: {aresta['relacao']}"

    ids_nos = []

    for no in lista_nos:
        ids_nos.append(no["id"])

    if aresta["origem"] not in ids_nos:
        return False, f"Nó de origem inexistente: {aresta['origem']}"

    if aresta["destino"] not in ids_nos:
        return False, f"Nó de destino inexistente: {aresta['destino']}"

    return True, "Aresta válida."


aresta_valida, mensagem = validar_aresta(
    aresta_def_funcao,
    nos,
)

print(f"Aresta válida? {aresta_valida}")
print(f"Resultado: {mensagem}")
```

### Saída 1 - stdout

```text
Aresta válida? True
Resultado: Aresta válida.
```

## Célula 16 - Código

ID da célula: `8ed2fd33`.
Execução: `13`.

```python
# ============================================================
# PROJETO: PYTHON COM GRAFOS
# NOTEBOOK: 00_definicao_ontologia
# CELULA: 16
# OBJETIVO: Testar uma aresta com nó de destino inexistente
# ============================================================

aresta_invalida = {
    "origem": "KW_DEF",
    "destino": "CONC_PARAMETRO",
    "relacao": "recebe",
    "descricao": "Uma função pode receber parâmetros.",
    "fonte_url": "https://docs.python.org/pt-br/3/tutorial/controlflow.html#defining-functions",
    "status": "em validação",
}

aresta_valida, mensagem = validar_aresta(
    aresta_invalida,
    nos,
)

print(f"Aresta válida? {aresta_valida}")
print(f"Resultado: {mensagem}")
```

### Saída 1 - stdout

```text
Aresta válida? False
Resultado: Nó de destino inexistente: CONC_PARAMETRO
```

## Célula 17 - Código

ID da célula: `53cd3055`.
Execução: `14`.

```python
# ============================================================
# PROJETO: PYTHON COM GRAFOS
# NOTEBOOK: 00_definicao_ontologia
# CELULA: 17
# OBJETIVO: Criar e validar o nó Parâmetro
# ============================================================

no_parametro = {
    "id": "CONC_PARAMETRO",
    "label": "Parâmetro",
    "tipo": "parâmetro",
    "descricao": "Nome definido na função para receber um valor.",
    "fonte_url": "https://docs.python.org/pt-br/3/tutorial/controlflow.html#defining-functions",
    "versao_python": "3.12",
    "status": "em validação",
}

no_valido, mensagem = validar_no(no_parametro)

print(f"Nó válido? {no_valido}")
print(f"Resultado: {mensagem}")
```

### Saída 1 - stdout

```text
Nó válido? True
Resultado: Nó válido.
```

## Célula 18 - Código

ID da célula: `21e6217b`.
Execução: `15`.

```python
# ============================================================
# PROJETO: PYTHON COM GRAFOS
# NOTEBOOK: 00_definicao_ontologia
# CELULA: 18
# OBJETIVO: Cadastrar o nó Parâmetro e revalidar a aresta
# ============================================================

nos.append(no_parametro)

aresta_valida, mensagem = validar_aresta(
    aresta_invalida,
    nos,
)

print(f"Quantidade de nós cadastrados: {len(nos)}")
print(f"Aresta válida? {aresta_valida}")
print(f"Resultado: {mensagem}")
```

### Saída 1 - stdout

```text
Quantidade de nós cadastrados: 3
Aresta válida? True
Resultado: Aresta válida.
```

## Célula 19 - Código

ID da célula: `ed6badd4`.
Execução: `16`.

```python
# ============================================================
# PROJETO: PYTHON COM GRAFOS
# NOTEBOOK: 00_definicao_ontologia
# CELULA: 19
# OBJETIVO: Reunir as primeiras arestas em uma lista
# ============================================================

aresta_funcao_parametro = aresta_invalida

arestas = [
    aresta_def_funcao,
    aresta_funcao_parametro,
]

print(f"Quantidade de arestas cadastradas: {len(arestas)}")
print()

for aresta in arestas:
    print(
        f"{aresta['origem']} "
        f"-> {aresta['relacao']} "
        f"-> {aresta['destino']}"
    )
```

### Saída 1 - stdout

```text
Quantidade de arestas cadastradas: 2

KW_DEF -> define -> CONC_FUNCAO
KW_DEF -> recebe -> CONC_PARAMETRO
```

## Célula 20 - Código

ID da célula: `b888b5ba`.
Execução: `não executada`.

_Célula de código vazia._
