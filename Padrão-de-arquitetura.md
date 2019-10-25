É uma forma de organizar o código, que influencia em performance, entendimento do código, escrita do código.

## MVVM (Model-View-ViewModel)
- Baixo acoplamento
- Coesão (objetividade)

### Camada ViewModel (camada lógica)
- Busca
- Banco de Dados
- 

### Camada View (camada de visualização)
- Activity/ fragments
- Adapters

### Camada Model
- Entity (classes)
- DAO
- RoomDatabase

## Jetpack
É uma caixa de ferramentas que envolvem arquitetura, UI, Foundation, Behavior. Atende até versões anteriores, como a API 15.


## Architecture Components

### ViewModel
Ajuda no tratamento para não perder estado da activity quando se gira a tela, por exemplo.
Um ViewModel para cada view

### LiveData
É uma classe de suporte de dados que pode ser observada dentro de um determinado ciclo de vida. LiveData é só um tipo de leitura, ou seja, o dado não pode ser mudado indiretamente. É como se fosse um dado totalmente encapsulado, que só pode ser manipulado no mutableLiveData, em uma ViewModel

## mutableLiveData<T>
Permite alterar um LiveData 

## TypeConverters
É uma annotation que ajuda a converter tipos de dados. Funciona diretamente com métodos.

## Composite Disposable
Gerencia a memória do aparelho consumida pelas threads.

