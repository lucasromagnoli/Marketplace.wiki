# Desafio

Nesse terceiro desafio você irá melhorar a aplicação desenvolvida durante o terceiro módulo com as seguintes funcionalidades:

- Armazene as intenções de compra (Purchase) no MongoDB criando um Model e salvando os dados da purchase no método `store` do PurchaseController;
- Crie uma nova rota para o vendedor aceitar uma intenção de compra declarando o item como vendido e a partir desse momento o anúncio não deve ser mais exibido nas listagens e não deve ser mais possível realizar uma intenção de compra para esse anúncio;
- O Ad deve possui um campo adicional chamado `purchasedBy` que armazena o ID da Purchase que o vendedor aceitou, caso esse campo esteja presente, quer dizer que o anúncio foi vendido;

# Realizando o desáfio
[72526e6](https://github.com/lucasromagnoli/Marketplace/commit/09e4011c220ecd40c53a1cd4ef38d948222415fe)
[09e4011](https://github.com/lucasromagnoli/Marketplace/commit/48009aa9cecaf58f69aabef38b64d445b564cdbe)
[48009aa](https://github.com/lucasromagnoli/Marketplace/commit/5bb054434e6a24e4fc81293260f6c763d68d9ddd)