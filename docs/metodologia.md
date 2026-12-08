# Metodologia

## 1. Propósito

Este documento define como os conteúdos da linguagem Python serão analisados e representados por meio de grafos direcionados.

A metodologia deverá permitir a construção progressiva de duas representações:

1. uma malha geral, destinada a representar os principais elementos da linguagem Python e suas relações;
2. malhas contextuais, destinadas ao estudo detalhado de assuntos específicos.

Cada conceito será representado como um nó, e cada relação entre conceitos será representada como uma aresta direcionada.

## 2. Princípios

A construção das malhas seguirá os seguintes princípios:

- rastreabilidade das definições até suas fontes;
- uso de relações com significado explícito;
- separação entre conceitos gerais e exemplos de aplicação;
- expansão progressiva, iniciando por contextos pequenos;
- validação dos nós e das arestas antes da exportação;
- compatibilidade dos arquivos produzidos com o Gephi;
- registro da versão do Python associada ao conteúdo.

## 3. Nós

Um nó representa uma entidade identificável no domínio estudado. Cada nó deverá possuir um identificador único e um tipo claramente definido.

Inicialmente, serão adotados os seguintes tipos de nós:

- conceito;
- palavra-chave;
- função;
- classe;
- objeto;
- método;
- atributo;
- parâmetro;
- tipo de dado;
- operador;
- estrutura de controle;
- módulo;
- exceção;
- exemplo;
- fonte documental.

Nós com significados diferentes deverão possuir identificadores diferentes, mesmo que apresentem nomes semelhantes.

## 4. Arestas

Uma aresta representa uma relação direcionada entre dois nós.

Cada aresta deverá possuir:

- um nó de origem;
- um nó de destino;
- um tipo de relação;
- uma descrição ou justificativa;
- uma fonte documental, quando aplicável.

A direção da aresta deverá permitir a leitura:

> nó de origem → relação → nó de destino

Exemplo:

> classe → possui → método
