### Intro
En este workshop vamos a replicar la aplicación web que se hizo en el [workshop de React](https://github.com/leoasis/workshop-pensando-en-react) que hizo nuestro amigo @lenny. Se trata de una app que permite ver artistas de **Spotify** y marcar algunos de ellos como favoritos.

Para eso tendremos una aplicación con navegación basada en tabs: uno para la `Home` que muestra el listado de todos los artistas y otro de `Favoritos` en el que veremos sólo aquellos que seleccionemos como nuestros preferidos.

### Creando el proyecto
1. Descargá el Expo XDE
1. Abrilo y registrate/logueate
1. Creá un nuevo proyecto basado en Tab Navigation
1. Una vez creado ya podés ver tu app abriendo un emulador (clickeando Device) o desde un dispositivo (clickeando Share y escaneando el código QR)
1. Por otro lado, en el editor de código que prefieras abrí el proyecto para empezar a hacer cambios. La pantalla inicial del proyecto que genera **Expo** puede ser de mucha ayuda para ir conociendo las funcionalidades que nos da **React Native** sumado a **Expo**, entre ellos:
 * **Live Reload**: al hacer un cambio en tu código la aplicación **se reinicia** con los cambios aplicados
 * **Hot Reload**: al hacer un cambio en tu código la aplicación **NO se reincia** pero muestra los cambios aplicados. (NOTA: en ciertos casos los cambios no se reflejan y hace falta reiniciar la app)

### Definiendo la estructura básica de tabs y pantallas
Siempre es recomendable usar un sistema de versionado desde el principio de nuestro proyecto, en este caso usando `git`. Por eso lo primero que vamos a hacer es hacer un _commit_ inicial.

Vamos a empezar armando la estructura de nuestro proyecto que va a consistir en dos tabs (`Home` y `Favoritos`). Para eso vamos a borrar parte del código que nos provee Expo al crear el proyecto y dejar solamente esos dos tabs vacíos. En particular, borramos `SettingsScreen.js`, renombramos `LinksScreen.js` a `FavoritesScreen.js` (usando `git mv` !!), cambiamos los títulos de los tabs en `MainTabNavigator.js` y borramos el contenido de ambas _screens_.

Volvemos a hacer otro _commit_ para empezar nuestro proyecto de manera _más limpia_.

### Armando un componente para mostrar cada artista
En React Native los estilos tienen dos grandes particularidades:
- Se definen por cada componente y en forma de objeto de JS (**CSS in JS**)
- Suele usarse **Flexbox** para definir la estructura (o _layout_)

Esto es un cambio de paradigma si venimos de la web, donde estamos acostumbrados a usar **CSS** y rara vez usamos **Flexbox**. Estos cambios tienen fuertes fundamentos, sobre todo el de estilos _inline_, que pueden ver [acá](http://blog.vjeux.com/2014/javascript/react-css-in-js-nationjs.html).

En este caso vamos a armar un componente que llamaremos `Artista` para mostrar la información de cada artista. Para eso:
1. Creamos un nuevo archivo `Artista.js` dentro de la carpeta `components`
1. Definimos la estructura básica del componente (podés usar [esta estructura](#estructura-para-componente-de-artista) sin estilos para comenzar)
    > TIP: usar un `backgroundColor` distinto para cada sección puede ser muy útil para esta tarea!
1. Agregamos la imagen del artista usando el componente [`<Image>`](https://facebook.github.io/react-native/docs/image.html) de React Native. 
    > TIP: las imágenes que usamos via _network_ (es decir, no locales sino via url) necesitan un tamaño definido específicamente. Por defecto tienen un ancho y alto de 0 píxeles, probá con un `width` y `height` de 150 por ejemplo.
1. Usamos alguno de los [íconos de Expo](https://docs.expo.io/versions/latest/guides/icons.html) para marcar los artistas favoritos.
1. Definimos la estructura definitiva usando las propiedades de estilo `flexDirection`, `justifyContent`, `alignItems` junto con las ya conocidas `margin`, `textAlign`, etc.
1. Desde nuestra `HomeScreen` incluimos el componente que acabamos de crear y lo usamos. ([ayuda](#incluyendo-artista-en-la-home))
1. Por último, vamos a pasar el artista al componente `<Artista>` por una `prop`: movemos el objeto de artista de `Artista.js` a `HomeScreen.js`, pasamos esa información por una `prop` y la obtenemos desde el componente de `Artista.js`. ([ayuda](#agregar-prop-para-artista)

###
    
#### Ayudas
##### Estructura para componente de Artista
```js
import React, { Component } from 'react'
import { View, Text, Image, StyleSheet } from 'react-native'

const artist = {
  name: 'Luis Alberto Spinneta',
  image: 'https://lh6.googleusercontent.com/eOcwBtI4_kBP2prhL0A5puNNUCNAlawW6guVHltl6L4=s865-no',
}

export default class Artista extends Component {
  render() {
    return (
      <View style={styles.container}>
        <Image source={{ uri: artist.image }} style={styles.image} />
        <View style={styles.info}>
          <Text style={styles.nombre}>{artist.name}</Text>
          <Text style={styles.corazon}>Icono corazon</Text>
        </View>
      </View>
    )
  }
}

const styles = new StyleSheet.create({
  container: {},
  image: {},
  info: {},
  nombre: {},
  corazon: {},
})

```

##### Incluyendo Artista en la Home
```js
import Artista from '../components/Artista'
...
render() {
  ...
    <Artista />
  ...
}
```

##### Agregar prop para artista
```js
/* HomeScreen.js */
import Artista from '../components/Artista'

const artista = {
  name: 'Luis Alberto Spinneta',
  image: 'https://lh6.googleusercontent.com/eOcwBtI4_kBP2prhL0A5puNNUCNAlawW6guVHltl6L4=s865-no',
}

...
render() {
  ...
    <Artista datos={artista} />
  ...
}

/* Artista.js */
render() {
  const { datos: { name, url } } = this.props
  ...
}
```


### Conclusión
#### De React a React Native
- La curva de aprendizaje de React Native es mucho menor si ya conocemos React y lo que se aprende en un lado suele servir para el otro
- Reusar código es posible pero... la UI suele cambiar bastante de web a mobile, por lo que nos conviene manejarlo por separado. Lo bueno es que la parte de _lógica de la aplicación_ suele poderse aprovechar casi en su totalidad.
- 