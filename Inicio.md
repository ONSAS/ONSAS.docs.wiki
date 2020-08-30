## Pasos para desarollar documentación

1) Instalar Julia. En ubuntu, por ejemplo sería: 
```bash
$ sudo apt-get install julia
```

2) Abrir una sesion de Julia, instalar `Documenter.jl` y descargar el repo de tutoriales.

```julia
julia> ] add Documenter

julia> ] dev http://github.com/ONSAS/ONSAS_Tutorials
```

3) Editar los documentos. Para visualizar la documentación localmente, ejecutar el archivo `make.jl` dentro de la carpeta `docs`:

```bash
$ cd ~/.julia/dev/ONSAS_Tutorials

$ julia docs/make.jl
```

La documentacion será generada en la carpeta `docs/build`.

## Herramientas

- [Tutorial para configuar JupyerLab](https://subscription.packtpub.com/book/application_development/9781788998369/1/ch01lvl1sec23/configuring-julia-to-work-with-jupyterlab
)

## Integracion con Julia: uso no interactivo

- Intercambiar archivos con [MAT.jl](https://github.com/JuliaIO/MAT.jl).

## Integracion con Julia: uso interactivo

- Instalar [Cxx.jl](https://github.com/JuliaInterop/Cxx.jl) en julia v1.3; [ver comentarios](https://discourse.julialang.org/t/how-to-get-libllvm-9-0-1-so-on-ubuntu-18-04-required-by-cxx-package/40950)
- Instalar [OctCall.jl](https://github.com/JuliaInterop/OctCall.jl)