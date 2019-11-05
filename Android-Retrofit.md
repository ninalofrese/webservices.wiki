## Dependências e autorizações

O **Android Retrofit** é uma API desenvolvida pela Square seguindo padrão REST, fornecendo um padrão simples de implementação para transmissão de dados entre aplicação e servidor, que faz uso do JSON. Ela geralmente não é implementada sozinha, oferecendo implementação com programação reativa (RXJava) e com outras bibliotecas, como o **GSON**, que converte de Java para JSON. O **Facebook Stetho** é uma biblioteca de depuração OpenSource desenvolvida pela equipe do Facebook. Quando habilitada, os desenvolvedores ganham acesso ao Chrome Developers Tools, tendo assim uma experiência de “debugging” rica e interativa. Um item a mais é o Picasso, que permite carregar imagens pela url de forma simples e fácil.

```
/*############################ Retrofit ######################################*/
implementation "com.squareup.retrofit2:adapter-rxjava2:2.3.0"
implementation "com.squareup.retrofit2:retrofit:2.4.0"
implementation "com.squareup.okhttp3:logging-interceptor:3.4.1"
    
/*########################## Facebook Sthetho ################################*/
implementation "com.facebook.stetho:stetho:1.5.0"
implementation "com.facebook.stetho:stetho-okhttp3:1.5.0"

/*############################ Gson: Json Converter ##########################*/
implementation "com.google.code.gson:gson:2.8.5"
implementation "com.squareup.retrofit2:converter-gson:2.4.0"
/*############################################################################*/

/*############################ Picasso ##########################################*/
implementation 'com.squareup.picasso:picasso:2.71828'
``` 

Depois disso, é bom já autorizar o app para usar a internet, colocando o código abaixo dentro de `<manifest>` no AndroidManifest.xml:

```
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```

## Conexão com a API na camada model

Duas coisas são necessárias para fazer a conexão com o banco. Uma interface API, que concentra as buscas de dados na API, e a classe Service, que possui os parâmetros de conexão.

```
public interface API {
    @GET("comics?")
    Single<ComicsResponse> getComics(
        @Query("format") String format,
        @Query("formatType") String formatType,
        @Query("noVariants") boolean noVariants,
        @Query("orderBy") String orderBy,
        @Query("ts") String ts,
        @Query("hash") String hash,
        @Query("apikey") String apikey);
}
```

E a classe Service, que geralmente tem o mesmo código.

```
public class ApiService {
    // Url base da api
    private static final String BASE_URL = "https://gateway.marvel.com:443/v1/public/";
    // Instância que criaremos do retrofit
    private static Retrofit retrofit;
    private static Retrofit getRetrofit() {

    if (retrofit == null) {
    // configurações da conexão, onde podemos setar o timeout e outras opções para as requisições
    
        OkHttpClient.Builder httpClient = new OkHttpClient.Builder();
        httpClient.readTimeout(30, TimeUnit.SECONDS);
        httpClient.connectTimeout(30, TimeUnit.SECONDS);
        httpClient.writeTimeout(30, TimeUnit.SECONDS);

        // Inicializamos o retrofit
        retrofit = new Retrofit.Builder()
        // Url obrigatória
        .baseUrl(BASE_URL)
        // adapter para o uso do RXJava
        .addCallAdapterFactory(RxJava2CallAdapterFactory.create())
        // Conversor que transforma-rá o json recebido em classes Java
        .addConverterFactory(GsonConverterFactory.create())
        // Adicionamos as configurações de requisição configurado acima
        .client(httpClient.build())
        // Construímos o objeto retrofit
        .build();
    }
        return retrofit;
    }
    
    // Retornamos a instância da API criada com o retrofit
    public static API getApiService() {
        return getRetrofit().create(API.class);
    }
}
```

## Retrofit na camada ViewModel

É na camada ViewModel que tem as regras de negócio, ou seja, toda a lógica passar parâmetros para pesquisar na API entram aqui, mas é possível ter um arquivo repository que faça essa intermediação, mas é totalmente opcional. A implementação do Retrofit nesta camada é com o RX Java, então não é muito diferente do que já era feito.
