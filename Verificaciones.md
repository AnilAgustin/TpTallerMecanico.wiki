# Ejemplos de Verificaciones realizadas

A continuación se mostrarán algunos ejemplos de verificaciones realizadas en el trabajo, tomando como clase modelo para la exposición, la clase _MarcaImplementacion_.
***
Aquí se puede ver la asignación del nombre de la marca en mayúsculas, para que la próxima vez que se intente agregar una marca, se verifique que no exista en la base de datos. (La implementación del código esta resumida para visualización del lector).

     public void actualizar(Marca marca){
        

        //Setteamos el nombre ingresado en mayúsculas
        marca.setNombre(marca.getNombre().toUpperCase());
     }
***
En este caso se puede visualizar una verificación realizada para que no se puedan ingresar caracteres vacíos. También se observa como se verifica que no exista una marca con el mismo nombre en la base de datos, para así poder guardarla.

        //Controlamos que el nombre no este con caracteres vacíos
        if (!nombreMarca.trim().isEmpty()) {//Para que no se ingresen solamente caracters vacios
            
            //Si el nombre ingresado no existe en la BD se guarda la marca
            if (marcaExistente == null) {
                marcaDao.save(marca);



***
Otro fragmento de código, en donde en este caso se puede observar la verificación que se realiza para que no se pueda ingresar una marca ya existente en la base de datos. Se toma el nombre de la marca existente y se verifica su estado, en el caso de que este con estado False (estado para determinar que esta inactiva), se procede a cambiar su estado a True (estado para determinar que una marca esta activa).


        //Métodos de marcaDao que se encargan de comunicarse con la base de datos para obtener (o no) un objeto marca especifico
        Marca marcaExistente = marcaDao.findById(marcaId).orElse(null);
        Marca marcaExistenteByNombreAndEstado = marcaDao.findByNombreAndEstadoFalse(nuevoNombre);

        //En el caso de que el nombre ingresado ya exista en la base de datos y se encuentre en estado eliminado(false)
        //lo activamos
        if (marcaExistenteByNombreAndEstado!=null) {
            activarMarca(marcaExistenteByNombreAndEstado);
        } 
***
## Otros ejemplo de verificaciones
En este pedazo de código, perteneciente a la clase _Marca_, se pueden ver las verificaciones que se llevan a cabo luego de que un dato sea ingresado por el usuario al momento de definir el nombre de la Marca que quiere agregar.

    @NotEmpty(message = "El campo no debe estar vacio")
    @Size(max=50, message = "El nombre de la marca no debe superar los 50 caracteres")
    @Pattern(regexp = "^(?!\s*$)[a-zA-Z\s]+$",message = "El nombre de la marca debe contener solo caracteres alfabeticos")    
    private String nombre;
