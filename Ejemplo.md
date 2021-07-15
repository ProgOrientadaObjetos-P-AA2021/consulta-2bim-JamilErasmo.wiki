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