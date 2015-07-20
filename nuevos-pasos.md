* instalr el git
* link de nodejs a node
* permisos de la carpeta tmp del usuario
* hacer npm install en la carpeta principal
* hacer el npm install en la carpeta del proyecto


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
* instalar nodejs y gulp
```sh
sudo apt-get install nodejs npm
sudo npm install gulp -g
```
* instalar el nw0.12 desde el ppa
```sh
sudo add-apt-repository ppa:llxdev/trusty
sudo apt-get update
sudo apt-get install nwjs0.12
```

## Empezar una nueva funcionalidad
* Actualizar la rama master y crear una rama nueva
```sh
git fetch upstream
git checkout master
git merge upstream/master
git checkout -b NOMBREDELARAMA
git push origin NOMBREDELARAMA:NOMBREDELARAMA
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
git pull https://github.com/USUARIODEQUIENVALIDAR/cloudbook.git NOMBREDELARAMA
cd src; npm install; cd ..
nw0.12 src
```