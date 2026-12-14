# JS Treinos 🚀

Aqui eu estudo e treino JavaScript

A ideia é praticar lógica, funções, manipulação de arrays e etc.

## Exemplo em JavaScript

```javascript
// Função para gerar números aleatórios e filtrar apenas os pares
function gerarNumerosPares(qtd) {
    const numeros = Array.from(
        { length: qtd },
        () => Math.floor(Math.random() * 100)
    );

    return numeros.filter(n => n % 2 === 0);
}

console.log("Números pares:", gerarNumerosPares(10));
```
