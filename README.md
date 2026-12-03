# QA Portfolio – Swag Labs

Projeto de testes manuais funcionais na loja de demonstração [Swag Labs](https://www.saucedemo.com), feita para prática de testes.

## Objetivo
Validar os fluxos principais de compra (login, catálogo, carrinho, checkout e logout) e documentar os defeitos encontrados.

## O que tem aqui
| Arquivo | Conteúdo |
|---|---|
| [plano-de-teste.md](plano-de-teste.md) | Escopo, ambiente e critérios |
| [casos-de-teste.md](casos-de-teste.md) | 18 casos de teste com resultado da execução |
| [bug-reports.md](bug-reports.md) | 5 bugs documentados com passos para reproduzir |
| [evidencias/](evidencias/) | Prints dos bugs |

## Resumo da execução
- 18 casos executados
- 7 passaram / 11 falharam
- 5 bugs documentados (2 alta, 2 média, 1 baixa severidade)

## Técnicas usadas
- Teste funcional manual (caixa preta)
- Teste exploratório
- Comparação entre perfis de usuário (`standard_user` como referência)
- Particionamento de entradas válidas e inválidas no login e checkout

## Próximos passos
- Automatizar os casos de login e checkout
- Testes de API com Postman

---
Autor: Caio Marcelo Brunelli da Silva – [LinkedIn](https://www.linkedin.com/in/caiobrunelli)
