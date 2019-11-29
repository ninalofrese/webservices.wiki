## Testes unitários

Rodam de forma isolada, preferencialmente testando apenas uma parte da lógica do código como um todo.

- Métodos são a menor unidade para ser testável. Quanto mais curto ele for, melhor.
- JUnit é um framework de testes unitários para Java
- Fica em uma pasta chamada `test`

```
public class ExampleUnitTest {

    @Test
    public void calcularMediaDosBimestres() {
        MainActivity mainActivity = new MainActivity();
        assertEquals((Double) 9.0, mainActivity.calcularMedia(10.0, 8.5, 10.0, 7.5));
    }
}
```

## Testes instrumentados (UI)

Simula o máximo de fidelidade possível uma situação real de uso do produto. Se usa emuladores de aparelhos diversos, ou farm de aparelhos para realizar os testes direto.

- Testa as views e usa o Espresso, testando as expectativas e interações do usuário
- Fica em uma pasta chamada `androidTest`

```
@RunWith(AndroidJUnit4.class)
public class ExampleInstrumentedTest {
    @Rule
    public ActivityTestRule<MainActivity> testRule = new ActivityTestRule<>(MainActivity.class);

    @Test
    public void testeActivityCalculo() {
        onView(withId(R.id.bimestre1)).perform(typeText("10"));
        onView(withId(R.id.bimestre2)).perform(typeText("8.5"));
        onView(withId(R.id.bimestre3)).perform(typeText("10"));
        onView(withId(R.id.bimestre4)).perform(typeText("7.5"));

        onView(withId(R.id.calcular)).perform(click());

        onView(withText("Nota final: 9.0")).check(matches(isDisplayed()));
    }
}
```

## TDD (Test Driven Development)

É o desenvolvimento orientado por testes onde escrevemos nossos testes antes de escrever o código de produção

1. Escreva um teste que falha
2. Faça o código funcionar
3. Refactor: Elimine redundâncias