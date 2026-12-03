# Casos de Teste – Swag Labs

Ambiente: Chrome, Windows 10 – execução em 03/12/2026

| ID | Título | Usuário | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|---|---|
| CT01 | Login com credenciais válidas | standard_user | Abre a página de produtos | Abriu | Passou |
| CT02 | Login com usuário bloqueado | locked_out_user | Mensagem de usuário bloqueado | "Sorry, this user has been locked out." | Passou |
| CT03 | Ordenar por nome Z-A | standard_user | Lista de Z para A | Ordenou corretamente | Passou |
| CT04 | Adicionar todos os produtos ao carrinho | standard_user | Contador mostra 6 | Mostrou 6 | Passou |
| CT05 | Remover produto pela lista | standard_user | Contador cai para 5 | Caiu para 5 | Passou |
| CT06 | Checkout com campos vazios | standard_user | Mensagem "First Name is required" | Exibiu a mensagem | Passou |
| CT07 | Checkout completo | standard_user | "Thank you for your order!" | Exibiu a mensagem | Passou |
| CT08 | Valor do subtotal no resumo | standard_user | "Item total: $113.95" | "Item total: $113.94999999999999" | Falhou (confirmar) |
| CT09 | Imagens dos produtos | problem_user | Cada produto com sua foto | Todos com a mesma imagem | Falhou |
| CT10 | Ordenar por preço (menor → maior) | problem_user | Lista ordenada por preço | Ordem não muda e o filtro volta para A-Z | Falhou |
| CT11 | Adicionar todos ao carrinho | problem_user | Contador mostra 6 | Só 3 produtos entram | Falhou |
| CT12 | Remover produto pela lista | problem_user | Contador diminui | Contador não muda | Falhou |
| CT13 | Abrir detalhe do produto | problem_user | Abre o Backpack | Abre o Fleece Jacket | Falhou |
| CT14 | Preencher Last Name no checkout | problem_user | Texto vai para Last Name | Texto vai para First Name e o checkout trava | Falhou |
| CT15 | Ordenar produtos | error_user | Lista ordenada | Aparece alerta de erro | Falhou |
| CT16 | Preencher Last Name no checkout | error_user | Campo aceita texto / bloqueia vazio | Campo não aceita texto e o checkout continua mesmo assim | Falhou |
| CT17 | Finalizar compra | error_user | "Thank you for your order!" | Botão Finish não faz nada | Falhou |
| CT18 | Remover produto pela lista | error_user | Contador diminui | Contador não muda | Falhou |

Para você explorar sozinho: `visual_user` (bugs visuais) e `performance_glitch_user` (lentidão no login).
