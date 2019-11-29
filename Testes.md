## Testes unitários

Rodam de forma isolada, preferencialmente testando apenas uma parte da lógica do código como um todo.

- Métodos são a menor unidade para ser testável. Quanto mais curto ele for, melhor.
- JUnit é um framework de testes unitários para Java

## Testes instrumentados (UI)

Simula o máximo de fidelidade possível uma situação real de uso do produto. Se usa emuladores de aparelhos diversos, ou farm de aparelhos para realizar os testes direto.

- Testa as views e usa o Espresso, testando as expectativas e interações do usuário
