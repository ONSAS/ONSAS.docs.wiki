## Pasos para desarollar documentación


### Instalar Julia

1) Instalar Julia. En ubuntu, por ejemplo sería: 
```bash
$ sudo apt-get install julia
```

### Instalar dependencias

2) Abrir una sesion de Julia e instalar dependencias:

```julia
julia> ]

(@v1.5) pkg>

(@v1.5) pkg> add Documenter
 
(@v1.5) pkg> add Plots

(@v1.5) pkg> add LaTeXStrings

(@v1.5) pkg> add BibTeX

(@v1.5) pkg> add https://github.com/lucianolorenti/BibTeXFormat.jl.git
```

Descargar repo de documentación:

```julia
(@v1.5) pkg> dev https://github.com/ONSAS/ONSAS_docs
```

### Editar, previsualizar y publicar

3) **Editar** los documentos en los que se quiera trabajar. 

4) Una vez finalizada la edición, para **previsualizar** la documentación localmente, ejecutar el archivo `make.jl` dentro de la carpeta `docs`:

En Linux:
```bash
$ cd ~/.julia/dev/ONSAS_docs

$ julia docs/make.jl
```
En Windows:
```bash
julia> cd (".julia\\dev\\ONSAS_docs")

julia> include(".\\docs\\make.jl")
```
La documentación será generada en la carpeta `docs/build`. Ejecutar el archivo de extensión `.HTML` para visualizarlo.

5) Para **publicar** el archivo, ejecutar desde la terminal:

```bash
cd ~/.julia/dev/ONSAS_docs

git add <name of file>
git commit -m "brief explanation of the file added/changed"
git push origin 
```

6) Crear el **Pull request** desde la branch de trabajo hacia la branch **master**.

## Herramientas

- [Tutorial para configuar JupyterLab](https://subscription.packtpub.com/book/application_development/9781788998369/1/ch01lvl1sec23/configuring-julia-to-work-with-jupyterlab
)

- Editores/visualizadores de markdown: [ReText (en linux)](https://www.fossmint.com/retext-a-powerful-text-editor-for-markdown-and-restructuredtext/)... JupyterLab, Otros?

## Integracion con Julia: uso no interactivo

- Intercambiar archivos con [MAT.jl](https://github.com/JuliaIO/MAT.jl).

## Integracion con Julia: uso interactivo

- Instalar [Cxx.jl](https://github.com/JuliaInterop/Cxx.jl) en julia v1.3; [ver comentarios](https://discourse.julialang.org/t/how-to-get-libllvm-9-0-1-so-on-ubuntu-18-04-required-by-cxx-package/40950)
- Instalar [OctCall.jl](https://github.com/JuliaInterop/OctCall.jl)
    - Usar julia v1.3.
    - Primero probar que Cxx compila.
    - Para que compile OctCall se puede requerir redireccionar alguna libreria. Por ejemplo,

```bash
[root@localhost 5.1.0]# cp /usr/lib64/libstdc++.so.6 /home/mforets/Tools/julia-1.3.1-linux-x86_64/julia-1.3.1/lib/julia
cp: overwrite '/home/mforets/Tools/julia-1.3.1-linux-x86_64/julia-1.3.1/lib/julia/libstdc++.so.6'? yes

# creo que no hace falta
[root@localhost 5.1.0]# cp /usr/lib64/libstdc++.so.6 /home/mforets/Tools/julia-1.3.1-linux-x86_64/julia-1.3.1/lib/
```

- ver https://discourse.julialang.org/t/glibcxx-3-4-26-not-found-in-rcall/29113/11

## Integracion con BibTex

- instalar el paquete [BibTeX.jl](https://github.com/JuliaTeX/BibTeX.jl)
- instalar [`BibTeXFormat.jl`](https://github.com/lucianolorenti/BibTeXFormat.jl).

```julia
] dev https://github.com/mforets/BibTeXFormat.jl.git
```

## Dependencias para compilar PDF
- lualatex
- python-pygments
- minted (en texlive/extras)