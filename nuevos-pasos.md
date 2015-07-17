##Colaboradores nuevos
* Forkear el proyecto cloudbook
* Git clone de tu copia en github desde tu ordenador. 
```sh
git clone https://github.com/NOMBREDEUSUARIOENGITHUB/cloudbook.git
```
* Añadir upstream a github
```sh
git remote add upstream https://github.com/cloud-book/cloudbook.git
```

## Empezar una nueva funcionalidad
* Actualizar la rama master y crear una rama nueva
```sh
git fetch upstream
git checkout master
git merge upstream/master
git checkout -b NOMBREDELARAMA
```

## Trabajo diario
```sh
git fetch upstream
ACTBRANCH=$(git branch | grep "*" | sed -e "s%^* %%g")
for x in `git branch | tr "\n" " " | sed -e "s%\*%%g"`; do git checkout $x; git merge upstream/master ; done
git checkout $ACTBRANCH
```
## Pasos para la validacion
```sh
cd /tmp
git clone https://github.com/cloud-book/cloudbook.git
cd cloudbook
git pull https:https://github.com/USUARIODEQUIENVALIDAR/cloudbook.git NOMBREDELARAMA
npm install ; cd src; npm install; cd ..

```