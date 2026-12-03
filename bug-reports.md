# Bug Reports – Swag Labs

**BUG01 – Campo "Last Name" grava o texto no "First Name" no checkout**
Severidade: Alta (impede a compra)
Ambiente: Chrome, Windows 10, usuário problem_user
Passos: 1. Login com problem_user 2. Adicionar um produto 3. Carrinho > Checkout 4. Preencher First Name, Last Name e Zip 5. Continue
Esperado: avançar para o resumo do pedido
Obtido: o Last Name substitui o First Name, o Last Name fica vazio e aparece "Error: Last Name is required"


**BUG02 – Botão "Finish" não conclui o pedido**
Severidade: Alta
Ambiente: error_user
Passos: 1. Login 2. Adicionar produto 3. Checkout 4. Preencher dados 5. Continue 6. Finish
Esperado: tela "Thank you for your order!"
Obtido: nada acontece, continua no resumo


**BUG03 – Ordenação por preço não funciona**
Severidade: Média
Ambiente: problem_user
Passos: 1. Login 2. Selecionar "Price (low to high)"
Esperado: produtos do mais barato para o mais caro
Obtido: a ordem não muda e o filtro volta para "Name (A to Z)"


**BUG04 – Clicar em um produto abre outro**
Severidade: Média
Ambiente: problem_user
Passos: 1. Login 2. Clicar no nome "Sauce Labs Backpack"
Esperado: página do Backpack
Obtido: abre a página do Fleece Jacket


**BUG05 – Todas as imagens de produto iguais**
Severidade: Baixa (visual)
Ambiente: problem_user
Passos: 1. Login 2. Ver a lista de produtos
Esperado: foto correspondente a cada produto
Obtido: a mesma imagem em todos



## Evidências

| Bug | Print |
|---|---|
| BUG01 | ![BUG01](evidencias/BUG01-last-name-no-first-name.png) |
| BUG02 | ![BUG02](evidencias/BUG02-finish-nao-conclui.png) |
| BUG03 | ![BUG03](evidencias/BUG03-ordenacao-preco.png) |
| BUG04 | ![BUG04](evidencias/BUG04-produto-errado.png) |
| BUG05 | ![BUG05](evidencias/BUG05-imagens-iguais.png) |
