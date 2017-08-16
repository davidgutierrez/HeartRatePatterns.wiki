En principio para probar la tesis se almacenaran los datos provenientes de https://physionet.org/physiobank/database/mimic2wdb/matched/ en una base de datos de arreglos, para el almacenamiento se usara SciDB

### SciDB

Es una sistema de manejo de datos en forma de arreglos (Array DBMS), que permite almacenar gran cantidad de arreglos del tamaño de big data. para facilitar la instalacion, se utiliza una de las maquinas virtuales que ya se encuentran configuradas con SciDB por los desarrolladores de SciDB (Paradigm4) en https://drive.google.com/drive/u/0/folders/0B7yt0n33Us0rT1FJdmxFV2g0OHc.

### Lenguaje y Librerias

Como lenguaje principal en el desarrollo, se utiliza *Python*, debido a que existen 2 librerias escritas en este lenguaje:

#### wfdb-python (https://github.com/MIT-LCP/wfdb-python)

Libreria que permite conectarse a las bases de datos de physionet y realizar analisis sobre los mismos


#### SciDB-Py (https://github.com/Paradigm4/SciDB-Py/tree/devel)

Libreria que permite conectarse a SciDB y realizar cargue de los datos, se utiliza la version que esta en Github *Devel* porque en estos momentos la version en los repositorios de python presenta problemas.

En el archivo [LoadData.ipynb](https://github.com/davidgutierrez/HeartRatePatterns/blob/master/Jupyter/LoadData.ipynb) se ve un Jupyter que contiene la explicacion de los prerequisitos necesarios para la carga de datos y algunos ejemplos de como estos son subidos

En el archivo [DataLoad.py](https://github.com/davidgutierrez/HeartRatePatterns/blob/master/Python/DataLoad.py) esta el codigo que se encarga tanto de descargar la información de Physionet, como de subirla a SciDB.