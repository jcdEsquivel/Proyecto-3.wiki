Pasos para crear los objetos wrapper editables para EJB. Esto para mantener el contenido de los EJB limpio.

## Pasos a seguir:

1. En la carpeta src/main/java, paquete com.treeseed.ejbWrapper crear una clase llamada > [_nombreDeEJB_]Wrapper>.
2. Ingresar el siguiente código:
`package com.treeseed.ejbWrapper;

class [_nombreDeEJB_]Wrapper {
import com.treeseed.ejb.[_claseDeEJB_];
    private [_claseDeEJB_] wrapperObject;
}`
3. Marcar el nombre del objeto.
4. En el Menú de arriba ir a >Source > --> > Generate Delegate Methods>