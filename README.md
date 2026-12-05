# Modelo Conceitual — Oficina Mecânica

Modelo conceitual de um sistema de controle e gerenciamento de ordens de serviço (OS) de uma oficina mecânica, feito como desafio prático de modelagem de dados.

## Objetivo

Criar o esquema conceitual do sistema a partir desta narrativa: clientes levam veículos à oficina para consertos ou revisões; cada veículo é designado a uma equipe de mecânicos, que identifica os serviços, preenche uma OS com data de entrega, valores de serviços (tabela de mão de obra) e peças; o cliente autoriza a execução; a mesma equipe avalia e executa os serviços.

## Entidades e relacionamentos

- **Cliente**: nome, telefone, endereço
- **Veículo**: pertence a um cliente
- **Ordem de Serviço**: número, data de emissão, valor total, status, data prevista
- **Mecânico**: código, nome, endereço, especialidade
- **Serviços Executados**: associados a uma OS
- **Peças**: código, valor — associadas às OS pelo relacionamento `Contém`

## Arquivos

- `modelo-conceitual-oficina.drawio` — diagrama editável (Draw.io)
- `modelo-conceitual-oficina.drawio.png` — imagem do diagrama para visualização rápida

## Como abrir

Abra o arquivo `.drawio` em [diagrams.net / Draw.io](https://app.diagrams.net/) ou visualize a imagem `.png` diretamente no GitHub.

## Autor

Thiago da Silva Gagliardi — [ThiagoGagliardi](https://github.com/ThiagoGagliardi). Projeto de estudo de modelagem de dados.
