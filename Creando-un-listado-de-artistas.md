### Creando un listado de artistas
Ya tenemos nuestro componente de `<Artista>` listo y ahora queremos mostrar más de uno.

#### Usando `<ScrollView>`
Si vamos a tener muchos artistas entonces necesitamos poder _scrollear_ sobre la pantalla de nuestro dispositivo y parece ideal usar el componente `<ScrollView>` que viene incluido en React Native.

Para poder probarlo podemos crear una lista de 500 artistas (500 Spinnetas por ahora) y mostrarlos todos dentro de un `<ScrollView>` haciendo 
```js
const artista = { name: ... }
const artistas = new Array(500).fill(artista)
...

render() {
  return <ScrollView style={styles.container}>
    {artistas.map(artista => <Artista datos={artista} />)}
  </ScrollView>
}
```

El problema con `<ScrollView>` es que hace un _render_ de todos los items (que pueden ser muchos!!) desde el principio: esto es lento y podría traer problemas de performance/memoria. Si miran la _barra de scroll_ a la derecha de la pantalla van a poder corroborar que todos los elementos ya están _renderizados_.

#### Usando `<FlatList>`
Por suerte existe otro componente que es parte de React Native que nos permite mostrar un listado de componentes pero mostrando solamente algunos de ellos (los que están en pantalla, más algunos de arriba y abajo). La diferencia con el `<ScrollView>` es que necesitamos definir un método que definir el _render_ de nuestro elemento usando una **prop** llamada `renderItem` que va a ser llamado con cada elemento de la lista que le pasamos por otra **prop** llamada `data`.
```js
  renderItem = ({ item }) => <Artista datos={item} />

  render() {
    return <FlatList data={artistas} renderItem={this.renderItem} />
  }
```

También es obligatorio especificar una `key` distinta para cada item, por lo que vamos a cambiar nuestro objeto de `artistas` de la siguiente manera
```js
const artistas = new Array(500).fill(artista).map((artista, i) => ({ ...artista, key: i }))
```

Ahora podemos notar que la vista se _renderiza_ más rápido y si miramos la _barra de scroll_ a la derecha de la pantalla van a poder corroborar que los elementos se van _cargando_ a medida que _scrolleamos_: a medida que nos acercamos al final nuevos elementos se _renderizan_.