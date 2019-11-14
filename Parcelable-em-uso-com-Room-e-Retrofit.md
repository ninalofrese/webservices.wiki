## É uma boa prática implementar Parcelable em POJOs quando se usa Room ou Retrofit?

A resposta é não, porque o Parcel não é um mecanismo de serialização de uso geral, então não é recomendável salvar estes dados no banco de dados ou enviar pela internet.

#### Quebraria o padrão do repository

O padrão atual na arquitetura de aplicativos é isolar o armazenamento de dados e transferir essa responsabilidade para um objeto "repository". O repositório conhece os detalhes de onde os dados vêm e vão (Room, Retrofit, Realm, etc.). O restante do aplicativo não sabe e nem se importa, pois apenas conversa com o repositório. Com esse padrão, você passaria identificadores entre atividades e fragmentos, e o repositório entregaria objetos com base nesses identificadores.

#### Ocultar detalhes da implementação

Sua UI deve funcionar com um conjunto ideal de classes de modelo, que não estão vinculadas a implementações específicas de armazenamento ou transferência de dados. Desta forma, se você optar por mudar sua implementação (de Room para Realm, por exemplo), suas alterações permanecerão isoladas e devem ter pouco efeito na UI. Se você usar um repositório, ele será responsável pela conversão das entidades do Room e das respostas do Retrofit em objetos de modelo padronizados que o restante do aplicativo saberá usar.

#### Fonte única da verdade

Depois de começar a distribuir objetos pelos extras do Intent, você está fazendo cópias. Se uma parte do seu app quiser modificar esse objeto de modelo, como o restante do aplicativos, que terá outras cópias dos dados, saberá sobre essas alterações? O ideal é você ter um repositório com uma API reativa (como o RX Java), onde o repositório é a parte que faz alterações nos dados. Em seguida, ele pode notificar outras partes interessadas sobre essas alterações, fornecendo uma versão atualizada do objeto de modelo.

#### Limites de memória IPC

Toda vez que você usa uma `Intent` com `startActivity()`, `startActivityForResult()`, `setResult()`, etc, o conteúdo dessa Intent é passado para um processo principal do sistema operacional, mesmo que a Activity iniciada esteja no mesmo processo que o código que está pedindo que a Activity seja iniciada. Existem limites de memória para o tamanho de uma Intent (de grosso modo, 1 MB ou menos). Passar objetos de um modelo pode funcionar OK agora, mas se mais tarde alguém adicionar um Bitmap ou algo ao modelo, você pode ter problemas.

### Como passar dados entre activities então?

- Pode-se passar um id e recuperar "direto" da API, usando o repository.
- Persistir os dados no banco de dados, e depois recuperar do banco buscando pelo ID.
- O [Event Bus](http://greenrobot.org/eventbus/documentation/how-to-get-started/) é bastante utilizado. É uma dependência leve (~ 40 KB), com performance similar ao `Parcelable`, que não pede boilerplate nos POJOs e tem implementação simples.
- Dá para fazer uma gambiarra e comunicar entre 2 fragments com o mesmo ViewModel. O segredo é passar o `getActivity()` dentro de `ViewModelProviders.of(getActivity()) ... `. Esse método só funciona se for feito entre 2 fragmentos e se eles compartilham a mesma activity. Não é muito indicado, porque aumenta o acoplamento.
- No caso de ser um dado que será reproduzido em várias activities, dá pra fazer um [Extend Livedata](- https://developer.android.com/topic/libraries/architecture/livedata#extend_livedata)

***

- https://developer.android.com/guide/components/activities/parcelables-and-bundles
- https://stackoverflow.com/a/56058763/12143117
- https://stackoverflow.com/a/49520552/12143117
- https://developer.android.com/topic/libraries/architecture/livedata#extend_livedata
- https://medium.com/google-developer-experts/viewmodels-under-the-hood-f8e286c4cc72