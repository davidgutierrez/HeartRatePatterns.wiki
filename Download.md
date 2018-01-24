## Maquina Virtual
1. Se necesita una maquina virtual en este caso se utilizo Ubuntu 14.04 LTS y se utilizaron las maquinas que ofrece SciDB para almacenar los datos provenientes de [MIMIC-III](https://physionet.org/physiobank/database/mimic3wdb/matched/) para en un futuro trabajo almacenar estos en base de datos de arreglos llamada SciDB, **No se utilizo SciDB al final porque estaba causando demora en los analisis el usarlo, pero si la maquina virtual**

### SciDB (https://paradigm4.atlassian.net/wiki/spacedirectory/view.action)

Es una sistema de manejo de datos en forma de arreglos (Array DBMS), que permite almacenar gran cantidad de arreglos del tamaño de big data. para facilitar la instalacion, se utiliza una de las maquinas virtuales que ya se encuentran configuradas con SciDB por los desarrolladores de SciDB (Paradigm4) en google Drive: [Version 15.12](https://drive.google.com/drive/u/0/folders/0B7yt0n33Us0rT1FJdmxFV2g0OHc) y [Version 16.9](https://drive.google.com/drive/u/0/folders/0BzNaZtoQsmy2aGNoaV9Kdk5YZEE).

#### Cambiar el Tamaño del Disco Duro

Si se descargara la totalidad de los datos que existen en MIMIC-III serian 3TB y el tamaño del disco con el que vienen esas maquinas es 20GB podemos cambiar el tamaño del disco con los siguientes comandos:

    VBoxManage clonehd "source.vmdk" "cloned.vdi" --format vdi
    VBoxManage modifyhd "cloned.vdi" --resize 51200
    VBoxManage clonehd "cloned.vdi" "resized.vmdk" --format vmdk

y después con Gparted, se puede Crecer el tamaño del DD y incluso generar una partición SWAP

### Lenguaje y Librerias

Como lenguaje principal en el desarrollo, se utiliza *Python*, debido a que existen 2 librerias escritas en este lenguaje:

#### [wfdb-python](https://github.com/MIT-LCP/wfdb-python)

Libreria que permite conectarse a las bases de datos de physionet y realizar analisis sobre los mismos


#### [SciDB-Py](https://github.com/Paradigm4/SciDB-Py)

Libreria que permite conectarse a SciDB y realizar cargue de los datos.

#### [qrs_detector](https://github.com/c-labpl/qrs_detector)
[![DOI](https://zenodo.org/badge/55516257.svg)](https://zenodo.org/badge/latestdoi/55516257)

Script que permite detectar los picos del QRS.

#### [Sklearn](http://scikit-learn.org/stable/index.html)

Librería con herramientas para mineria de datos y analisis de datos

    sudo pip3 install sklearn

#### [Oct2py](https://pypi.python.org/pypi/oct2py)

Librería que sirve de puente de Python a GNU Octave

    sudo pip3 install oct2py

#### [mimic-code](https://github.com/MIT-LCP/mimic-code)

No es una librería, pero si son los scripts que permiten llenar la base de datos de MIMIC y hacer análisis sobre los mismos.

### Explicacion
En el archivo [LoadData.ipynb](https://github.com/davidgutierrez/HeartRatePatterns/blob/master/Jupyter/LoadData.ipynb) se ve un Jupyter que contiene la explicacion de los prerequisitos necesarios para la carga de datos y algunos ejemplos de como estos son subidos

En el archivo [DataLoad.py](https://github.com/davidgutierrez/HeartRatePatterns/blob/master/Python/DataLoad.py) esta el codigo que se encarga tanto de descargar la información de Physionet, como de subirla a SciDB.