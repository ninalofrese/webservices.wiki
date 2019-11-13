## É uma boa prática implementar Parcelable em POJOs quando se usa Room ou Retrofit?

Não.

- Quebraria o padrão com o repository
- Os ciclos de vida são diferentes

### Como passar dados entre activities então?

Pode-se passar um id e recuperar

***

- https://stackoverflow.com/a/56058763/12143117
- https://stackoverflow.com/a/49520552/12143117