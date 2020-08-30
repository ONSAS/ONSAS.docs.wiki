Welcome to the ONSAS_Tutorials wiki!

---

## Pasos para desarollar documentacion

1) Instalar Julia.

2) Abrir una sesion de Julia, instalar `Documenter.jl` y descargar el repo de tutoriales.

```julia
julia> ] add Documenter

julia> ] dev http://github.com/ONSAS/ONSAS_Tutorials
```

3) Editar los documentos. Para visualizar la documentación localmente, ejecutar el archivo `make.jl` dentro de la carpeta `docs`:

```bash
$ cd home/mforets/.julia/dev/ONSAS_Tutorials

$ julia docs/make.jl
```

La documentacion será generada en la carpeta `docs/build`.