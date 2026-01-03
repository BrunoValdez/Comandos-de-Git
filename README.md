
COMANDOS DE GIT
1. inicializa el proyecto:
    git init  
2. sirve para preparar el repositorio para ejecutar despues una captura:
    git add . 
3. sirve para retornar del comando git add:
    git reset  
4. sirve para crear la captura del codigo asignandole un nombre:
    git commit -m "INGRESA NOMBRE DEL COMMIT"
5. se utiliza para recuperar la ultima captura reaizada dentro del repositorio:
    git checkout -- . 
6. sirve para ver un listado de todos los commit creados dentro del repositorio:
    git log
7. se utiliza para editar los commit:
    git commit --amend 
8. se utuliza para crear ramas dentro de un commit despues de la b( sigue el nombre de la rama):
    git checkout -b rama-heroes 
9. sirve para regresar a la rama master 
    git checkout master
10. borra la rama creada "rama-heroes":
    git branch -d rama-heroes 
11. toma los ultimos cambios y lo despliega en github:
    git push 
12. une el comando git add y git commit en uno solo:
    git commit -am 

CASO 1: 
Se usa para crear copias de seguridad y poder restaurar codigo
CASO 2: 
se usa para crear ramas que permiten modificar el codigo que tenga desplegado si generar ningun error
CASO 3: 
permite trabajar de manera colaborativa con otros programadores en tiempo real y unificar los proyectos de manera optima
CASO 4: 
permite subir mi respositorio a github y poder publicarlo en la web de manera simple y rapido