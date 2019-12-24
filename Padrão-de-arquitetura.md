É uma forma de organizar o código, que influencia em performance, entendimento do código, escrita do código e é otimizada para testes unitários e para o desenvolvimento multi-plataforma. É mais do que organizar em pastas, são camadas dos modelos.

## MVVM (Model-View-ViewModel)
- Baixo acoplamento
- Coesão (objetividade)
- Comunicação por métodos, não por interfaces como no MVP

### Camada ViewModel (camada lógica)
- Busca
- RxJava
- LiveData

> A camada **ViewModel** intermedia o Model e o View. É onde fica a regra de negócio.

### Camada View (camada de visualização)
- Activity/ fragments
- Adapters
- Interfaces listener

> Ao comunicar entre essas camadas, os intents/ bundles apenas transportam os dados que são populados nas camadas anteriores.

### Camada Model
- Entity (classes)
- DAO
- RoomDatabase
- Repository

> **Repository** é a camada intermediária entre data (DB/ API) e as ViewModels (que fazem o acesso aos dados). É opcional.

![MVVM](https://github.com/ninalofrese/webservices/blob/master/MVVMweb.jpg)

### Util/ Helper

Geralmente não fica dentro de nenhuma das camadas, porque pode conter métodos utilitários para qualquer lugar do app. Contém sempre métodos estáticos para coisas reutilizadas.

## [Jetpack](https://developer.android.com/jetpack)
É uma caixa de ferramentas que envolvem arquitetura, UI, Foundation, Behavior. Atende até versões anteriores, como a API 15. O Android Room é uma das ferramentas, assim como o LiveData, entre outros.

[Link interessante sobre a arquitetura e Jetpack](https://developer.android.com/jetpack/docs/guide#top_of_page)

## Architecture Components

### ViewModel

Ajuda no tratamento para não perder estado da activity quando se gira a tela, por exemplo. O ideal é gerar uma ViewModel para cada view, como uma forma de simplificar o entendimento do código, mas pode criar uma ViewModel que gerencie várias.

A diferença na criação de uma classe ViewModel é que ela herda de **ViewModel** ou **AndroidViewModel**. É mais recomendável usar o **AndroidViewModel** porque ele possui a classe Application no seu construtor, que pode ser passada como contexto pela biblioteca Room, por exemplo. A ViewModel não fornece o contexto e, em um possível upgrade para o Room ou algo que precise de contexto, teria que fazer a mudança para AndroidViewModel.

### [LiveData](https://developer.android.com/topic/libraries/architecture/livedata)

É uma classe de suporte de dados que pode ser observada dentro de um determinado ciclo de vida. LiveData é só um tipo de leitura, ou seja, o dado não pode ser mudado indiretamente. É como se fosse um dado totalmente encapsulado, que só pode ser manipulado no mutableLiveData, em uma ViewModel. Ela notifica o LifecycleOwner quando o banco de dados subjacente for alterado.

https://developer.android.com/topic/libraries/architecture/saving-states#options_for_preserving_ui_state

![LiveData](https://github.com/ninalofrese/webservices/blob/master/padraoarquiteturavalormvvm/livedata.png)

## mutableLiveData<T>
Permite a leitura e escrita de um LiveData.

## TypeConverters
É uma annotation que ajuda a converter tipos de dados. Funciona diretamente com métodos. Mais na parte de [Android Room](https://github.com/ninalofrese/BancoDeDados/wiki/BD-e-Android-Room#typeconverters)

## Composite Disposable

O Disposable é uma interface contendo dois métodos, `dispose()` e `isDisposed()`, que interrompe a recepção de dados pelo Observer (subscribe). É uma ferramenta do RxJava 2 que é usada para controlar o ciclo de vida do Observable, evitando que o Observable gere memory leaks no aparelho. O Composite Disposable (Descartável Combinado) é como se ele combinasse todos os disposables para serem encerrados ao mesmo tempo. Primeiro, usa o `diposable.add()` e depois o `disposable.close()`

Gerencia a memória do aparelho consumida pelas threads, então você adiciona todo o Observable ou Flowable dentro do disposable para gerenciar melhor o consumo de memória das threads.

- É melhor ter um disposable por Activity/Fragment, assim como um por ViewModel

## ViewModelFactory

Em alguns casos, você vai querer que um ViewModel já inicialize com algum valor, como por exemplo quando há dados que vêm de um Bundle. Uma maneira de fazer isso é com o ViewModelFactory, que permite que você defina um construtor personalizado para uma ViewModel que é chamada quando você usa o ViewModelProviders. Por padrão, é o ViewModelProviders que instancia o ViewModel com um Factory padrão.

Esses são alguns passos para ter um ViewModelFactory:

- Criar um ViewModel que tem um parâmetro no construtor
- Criar um ViewModelFactory para o ViewModel
- Fazer com que o Factory construa o ViewModel com o parâmetro do construtor
- Passar o ViewModelFactory junto com o ViewModelProviders

```
class ScoreViewModelFactory(private val finalScore: Int) : ViewModelProvider.Factory {
    override fun <T : ViewModel?> create(modelClass: Class<T>): T {
        if (modelClass.isAssignableFrom(ScoreViewModel::class.java)){
            return ScoreViewModel(finalScore) as T
        }
        throw IllegalArgumentException("Unknown ViewModel class")
    }
}
```

```
class ScoreViewModel(finalScore: Int) : ViewModel() {

    private val _score = MutableLiveData<Int>()
    val score: LiveData<Int>
        get() = _score

    init {
        Log.i("ScoreViewModel", "Final score is $finalScore")
        _score.value = finalScore
    }
}
```

```
viewModelFactory =
            ScoreViewModelFactory(ScoreFragmentArgs.fromBundle(arguments!!).score)
        viewModel = ViewModelProviders.of(this, viewModelFactory)
            .get(ScoreViewModel::class.java)
```

***

- [Comunicação entre View e ViewModel](https://android.jlelse.eu/mvvm-how-view-and-viewmodel-should-communicate-8a386ce1bb42)
- [ViewModel](https://medium.com/android-dev-moz/aac4-f971fed5d2a3)
- [Exemplo de MVVM e LiveData](https://proandroiddev.com/mvvm-architecture-viewmodel-and-livedata-part-1-604f50cda1)
- [Básico de LiveData](https://medium.com/android-dev-moz/aac5-9c56e6b4cffc)
- [Mais sobre transformations do LiveData](https://outline.com/u3Gt4z)
- [Uso de disposable em Kotlin](https://medium.com/the-kotlin-chronicle/managing-disposables-in-rxjava-2-the-less-bad-version-b3ff2b0b72a2)
- [Disposable under the hood](https://outline.com/MXNnGX)