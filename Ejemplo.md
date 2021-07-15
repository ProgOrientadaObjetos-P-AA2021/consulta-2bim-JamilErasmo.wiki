
### una tienda de CDs de música, y que tienes modelados tus productos de esta manera:

### interface Product {
###    val name: String
###    val stock: Int
###    val numberOfDisks: Int
###    val releaseDate: Int
}
### class CD : Product {
    ...
}
### El producto tiene una serie de propiedades que nuestra clase CD sobrescribirá de algún modo.
### El problema es que para los DVDs necesitas almacenar también la clasificación por edades, porque tienes que asegurarte de que no vendes películas no adecuadas según la edad del cliente.