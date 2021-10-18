# Introdução

Para fazer os testes, foi escolhida a classe AppendWordsStrategy que tem como funcionalidade receber uma string e, separar tudo que tá antes do último espaço da string em um prefixo (prefix) e o que vem depois, na parte não finalizada (unfinishedPart), apesar do código conter só uma condição (verifica se tem espaço na string), é necessário fazer vários casos de teste para garantir que a separação das duas substrings está sendo feita da maneira correta.

# Tabela de Condições e Decisões

| Condição | Situação para True | Situação Para False | Decisão |
|----------|---------------------|---------------------|---------|
| index >= 0 | index >= 0 (contém espaço em branco na string) | index < 0 (não contém espaço em branco na string ou string é vazia) | prefix recebe tudo até o último espaço em branco (inclusive o espaço em branco), unfinishedPart recebe tudo depois do espaço em branco |
| index < 0 | index < 0 (não contém espaço em branco na string ou string é vazia) |  index >= 0 (contém espaço em branco na string) | prefix recebe string vazia, unfinishedPart recebe toda a string (caso ela exista) |

# Tabela de Casos de Teste

| Input | Saída Esperada |
|-------|----------------|
| "" (String vazia) | prefix = "", unfinishedPart = "" |
| "Testando" (String sem espaço em branco) | Saída esperada: prefix = "", unfinishedPart = "Testando" |
| "Testando " (String com nada depois do último espaço em branco) | prefix = "Testando ", unfinishedPart="" |
| " Testando" (String começando com o último espaço em branco) | prefix = " ", unfinishedPart="Testando" |
| "prefix rest" (Espaço em branco entre duas strings) | prefix = "prefix ", unfinishedPart="rest" |
| "that is the prefix - rest" (Vários espaços em branco entre várias strings) | prefix = "that is the prefix - ", unfinishedPart = "rest" |

# Conclusão

Apesar dos testes terem funcionado corretamente, surgiu uma dúvida se o último espaço da string realmente deveria estar dentro do prefix visto que a ideia da função é separar as duas partes do input.