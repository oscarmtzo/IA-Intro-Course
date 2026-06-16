# Instrucciones para trabar en amb iente local

- se sugiere instalar `conda` en vez de usar `pip`ya que conda preinstala diversos paquetes de Python orientados hacia el Data Science 

## Conda 
- fuentes 🖇️: [Datacamp - Conda Cheat Sheet ](https://www.datacamp.com/cheat-sheet/conda-cheat-sheet)
- crear y activar ambiente local de conda:
  - si aparece el prefijo `(base)<host>@<user> %` en el `cli` prompt, está por defecto activado el mabiente global de conda, se sugiere desactivarlo:
    ```bash
    conda deactivate
    ```

    ```bash 
    conda create -p ./<.nombre_abiente_local> # crear ambiente local con nombre personalizado 
    #conda create --prefix 
    ```
- instalar pandas con conda:
    ```bash 
    conda install pandas 
    ```

- instalar el kernel de Python que usarás en Jupyter para ejecutar los notebooks de manera local dentro del proyecto:
    ```bash 
    conda install ipykernel 
    ```

- instalar `matplotlib` para visualizar gráficas de datos que crearemos con Python:
    ```bash
    conda install matplotlib
    ```

- instalar `seaborn` como segundo paquete para la ayuda de visualización de datos (graficación) con Python:
    ```bash
    conda install seaborn
    ```

- usar **Kernel** de Python dentro de VSCode para editar notebooks:
    ```bash
    python -m ipykernel install --user --name ia-python-cic --display-name "Python (.venv IA-Python-CIC)"
    ```
    - recargar ventana de vscode con `cmd + shift + p` > `Developer: Reload Window`
  - dentro del notebook canvas, seleccionar: 
    - Select another kernel
      - Jupyter kernel
      - ⭐️ **Python (.venv IA-Python-CIC)**