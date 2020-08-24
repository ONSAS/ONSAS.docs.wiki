# Cómo subir contenido

Los tutoriales se encuentra en la carpeta `https://github.com/ONSAS/ONSAS_Tutorials/tree/master/tutorials`.

- Para editar un tutorial existente, ubicar el archivo que contiene el tutorial, por ejemplo [linear_elastic.jl](https://github.com/ONSAS/ONSAS_Tutorials/blob/master/tutorials/LinearElastic/linear_elastic.jl) y editarlo directamente.

- Para crear un tutorial nuevo, generar un archivo `.jl` en una nueva carpeta o una carpeta existente bajo `tutorials`. Luego asegurarse que el archivo se lee en [generate.jl](https://github.com/ONSAS/ONSAS_Tutorials/blob/master/docs/generate.jl#L4), que es el script encargado de transforma el archivo fuente `.jl` a un documento `.md` que muestra la web html. Por último, editar el argumento `pages` dentro de `makedocs` [aqui](https://github.com/ONSAS/ONSAS_Tutorials/blob/master/docs/make.jl#L13), de forma que se incorpore el nuevo tutorial al panel de navegación de la documentación online.

El formato `.jl` es un archivo de Julia, con comandos adicionales que interpreta el paquete Literate. Por más información y opciones de formato, [ver la documentacion de Literate.jl](https://fredrikekre.github.io/Literate.jl/v2/).