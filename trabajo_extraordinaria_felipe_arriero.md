El codigo que he hecho trata de leer un archivo de tipo csv y almacenar el contenido del archivo en una matriz de caracteres llamada tabla. despues de eso se usa una funcion para saber en cuanto porciento ha aumentado o diminuido esa linea con respecto al tiempo y luego imprime tanto la tabla como los porcentajes calculados en un archivo aparte.

**estructura:**
***



Lo primero de todo es leer el archivo y almacenar los datos en la matriz.


```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

void incremento_en_porcentaje(char tabla[22][25][1000], int num_filas, FILE *pescritura);

int main()
{
    FILE *plectura;
    FILE *pescritura;
    plectura = fopen("Def.csv", "r");
    char vectorfila[1000];
    char *elemento;
    int i=0, k=0, p=0;
    char tabla[22][25][1000];
    int fila=0;

    if (plectura == NULL)
    {
        printf("Error al abrir el fichero de lectura");
        return 0;
    }
    else
    {
    int letra, columna;
    int fila = 0;
    for(fila = 0; fila < 22; fila++)
    {
        fgets(vectorfila, sizeof(vectorfila), plectura);
        printf("Fila: %s\n", vectorfila);
        elemento = strtok(vectorfila, ",");
        columna = 0;
        while(elemento)
        {
            if (elemento == NULL){
                break;
            }
              letra = 0;
            for(letra=0; elemento[letra] != '\0'; letra++)
            {
                tabla[fila][columna][letra] = elemento[letra];
            }
            printf("fila %i columna %i: %s\n, ",fila, columna, tabla[fila][columna]);
            tabla[fila][columna][letra] = '\0';
            elemento = strtok(NULL, ",");
            columna++;
        }
    }
fclose(plectura);
```

En esta primera parte lo que se hace es abrir el archivo y luego ir leyendo el archivo linea a linea con _fgets_, a continuacion lo almaceno en el vector al que he llamado vectorfila, seguido llamo elemento a cualquier cosa leida antes de una coma con esto me refiero a cada celda de la tabla, esto se consigue con _strtok_.
La celda de cada tabla es almacenada luego en una matriz de caracteres.

**escribir en el archivo**

para escribir en el archivo uso este codigo:

```
pescritura = fopen("incremento_tablas", "w");
    if (pescritura == NULL)
    {
        printf("Error al abrir el fichero de escritura");
        return 0;
    }
    else
    {
        for(k=0; k<22;k++)
        {
            fprintf(pescritura, "\n");
        	for(p=0; p<25; p++)
        	{
        	    fprintf(pescritura, "%s, ", tabla[k][p]);
			}
		}
    }
```

Este codigo lo que hace es crear un archivo tipo _txt_ y luego escribir los datos almacenados en la tabla en el archivo llamado incremento_tablas.

**funcion para ver el incremento**

```
void incremento_en_porcentaje(char tabla[22][25][1000], int num_filas, FILE *pescritura)
{
    for (i=0; i < num_filas; i++)
    {
        if(i>5)
        {
        char* palabra = tabla[i][0];
        float valorInicial = atof(&tabla[i][1]);
        float valorFinal = atof(&tabla[i][24]);

        float incremento_Porcentual = ((valorFinal - valorInicial) / valorInicial) * 100;

        printf("Incremento en la línea %d (%s): %.2f%%\n", i + 1, palabra, incremento_Porcentual);
        fprintf(pescritura, "Incremento en la línea %d (%s): %.2f%%\n", i + 1, palabra, incremento_Porcentual);
        }
    }
}
```


En esta funcion lo que hago es quitar las primeras 5 lineas de la tabla ya que estas 5 primeras no tienen datos numericos, y luego llamo a la primera columna de cada fila palabla ya que la primera columna de cada linea es el nombre de la linea. luego es simplemente cambiar los numeros de _char_ a _float_ con _atof_ y luego hacer el calculo que te permite saber el porcentaje en el que se ha incrementado cada fila de principio a fin. luego con el _printf_ y el _fprintf_ te imprime los porcentajes de cada linea en el terminal y el el archivo de escritura.

**fichero**
***
el fichero utilizado es el mismo que se ha utilizado en el anterior trabajo, el cual esta compuesto por 22 filas y 25 columnas.
![image](https://github.com/aigora/tw_E10X_2022_2023-pasion_de_cristo/assets/130755468/4f5afb8f-6fae-449f-841f-efb9b2e578d9)

**comparacion resultado con los primeros esbozos**
***

Al principio intenté almacenar solo los datos numéricos en una matriz de tipo _float_, pero luego vi que el comando _atof_ puede cambiar de _char_ a _float_ por lo que al final he acabado poniendolo todo en una misma matriz y luego he usado el comando atof para poder hacer los cálculos numéricos en la función. 


****