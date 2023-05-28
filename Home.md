# Procesamiento de datos de la generación mensual.

Nuestro programa se centra en dinamizar y facilitar el uso de los datos del fichero escogido, es un fichero simplificado que ha conseguido resolver 
algunos problemas planteados por la selección de un fichero mas complejo anteriormente, además de facilitar el uso de los datos se procede a utilizar los datos para cálculos estadísticos y como objetivo de visualización a través de matrices y vectores.

El código comienza por el desarrollo de un menú, en el caso del menú presente en nuestro programa nos hemos centrado en hacer que sea lo mas simple e intuitivo para el usuario generando submenús que permitan tener ordenadas las funciones del código, también contiene una salida y un espacio de ayuda que explica las funciones de cada apartado.

**Su estructura principal es la siguiente:** 


![Captura de pantalla 2023-05-27 200323](https://github.com/aigora/tw_E10X_2022_2023-pasion_de_cristo/assets/130755433/3e708c07-14c3-42c3-9995-290bdfef41de)

- Menú principal
    - Menú de visualización.
        - Funciones de visualización 
    - Menú de operaciones (_principalmente estadísticas_)
        - Funciones matemáticas.
    - Salida
    - Menú de ayuda (_contiene en su mayoría definiciones y explicaciones de las funciones de las distintas partes del código_)


Cabe destacar que después de adentrarse en las funciones dentro del menú y ser ejecutadas se volverá al menú principal con el objetivo de dar una sensación de sencillez y facilidad a la hora de su uso, puesto de manera simple, tras ejecutar una función se volverá al punto de partida, siempre y cuando no se busque salir del programa.

**Adentrándonos en el menú de visualización nos encontramos con las siguientes funciones:**


![Visualizacion_datos](https://github.com/aigora/tw_E10X_2022_2023-pasion_de_cristo/assets/130755433/dce4ffa5-b999-41b9-ac2e-5527d88049d9)

    - Visualización del csv: Esta función imprime en la terminal el archivo csv a través de caracteres.


 ```
     void leer_fichero(){
	int i;
	FILE *archivo;
	
	archivo = fopen("Def.csv", "r");
	if (archivo == NULL)
	{
		printf("Error al abrir el fichero.\n");
	}
	else 
	{
		printf("El fichero se ha abierto correctamente.\n");
		
		int LARGO_LINEA = 1024; // longitud maxima
	
   
    char linea[LARGO_LINEA]; // almacenar la linea actual
    char cajas[LARGO_LINEA]; // almacenar cada caja
    int cantidad_cajas = 0; // contador de cajas

    while (fgets(linea, LARGO_LINEA, archivo)) 
	{ 
        cantidad_cajas = 0; 

        for ( i=0 ; i < LARGO_LINEA && linea[i] != '\0'; i++) 
		{ 
            if (linea[i] == ',') { //encontrar una coma indica la existencia de una caja
                cajas[cantidad_cajas] = '\0'; 
                printf("%s ", cajas); 
                cantidad_cajas = 0;//reinicio de contador
            }
            else { 
                cajas[cantidad_cajas] = linea[i]; 
                cantidad_cajas++; // incrementamos el contador de caracteres de la caja
            }
        }

        // imprimimos la ultima caja
        cajas[cantidad_cajas] = '\0';
        printf("%s\n", cajas);
    
	}
    fclose(archivo); 
    
     }
 }

 ```

La función ubica las celdas del archivo(_formato de Excel_) para su posterior ordenación e impresión.


    -Visualización de líneas en especifico.

```
void leerLineaCSV( char *nombreArchivo, int nLinea) {
    FILE *archivo = fopen("Def.csv", "r");
    if (archivo == NULL) {
        printf("Error al abrir el fichero.\n");
        return;
    }

    char linea[1024];
    int cLineas = 1;
    while (fgets(linea, sizeof(linea), archivo) != NULL) {
        if (cLineas == nLinea) {
            printf("\nLinea %i:\n %s", nLinea, linea);
            break;
        }
        cLineas++;
    }

    fclose(archivo);
}
```

Esta función es una adaptación de la lectura completa pero deja seleccionar una línea del csv con el objetivo de imprimir solo ese fragmento.(_El código solo cuenta con la función, dentro del menú se implementa un código adicional para que el usuario introduzca la línea que desea ver_)

...


**Seleccionando el menú de operaciones, las opciones disponibles son:**


![Captura de pantalla 2023-05-28 110354](https://github.com/aigora/tw_E10X_2022_2023-pasion_de_cristo/assets/130755334/cecbce19-c436-4734-b9f2-e97e899a2197)

    - Media.

```
case 1:
            printf("Media:\n");
            MatrizArchivo(vector);
            			
            float med = media(vector, longitud);
	    printf("La media es: %f\n", med);
break;
```

Siendo "media":

```
float media(float vector[], int tamanio)
{
	float resultado;
	int i=0;
	for(i=0; i<tamanio; i++)
	{
		resultado = resultado + vector[i];
	}
	resultado=resultado/(i-1);
	
	return resultado
}
```

Esta opción imprime por pantalla los vectores del archivo numerados, de modo que el usuario puede fácilmente seleccionar los datos cuya media desea conocer, para después realizar el cálculo, sumando cada dato y dividiendo el resultado por el número de datos (menos 1 dado que el primer dato es el nombre del grupo y su valor es 0).

    - Varianza.

```
case 2:
            printf("Varianza:\n");
            MatrizArchivo(vector);
            			
            float var = varianza(vector, longitud);
            printf("La varianza es: %f\n", var);
break;
```

Siendo "varianza":

```
float varianza(float vector_2[], int tamanio_2)
{
	float suma_cuadrados=0, x=media(vector_2, tamanio_2), resultado;
	int i=0;
	for(i=0; i<tamanio_2; i++)
	{
	    suma_cuadrados=suma_cuadrados+(vector_2[i]-x)*(vector_2[i]-x);
	}
	resultado=suma_cuadrados/(tamanio_2-1);
	
	return resultado;
}
```
Esta opción imprime por pantalla los vectores del archivo numerados, de modo que el usuario puede fácilmente seleccionar los datos cuya variabilidad con respecto de su media desea conocer, para después realizar el cálculo, sumando el producto de la diferencia al cuadrado de cada dato menos la media y dividiendo el resultado por el número de datos (menos 1 dado que el primer dato es el nombre del grupo y su valor es 0).

    - Cuasivarianza.

```
case 3:
            printf("Cuasivarianza:\n");
            MatrizArchivo(vector);
            			
            float cuasi = cuasivarianza(vector, longitud);
            printf("La cuasivarianza es: %f", cuasi);
break;
```

Siendo "cuasivarianza":

```
float cuasivarianza(float vector_3[], int tamanio_3)
{
	float suma_cuadrados=0, x=media(vector_3, tamanio_3), resultado;
	int i=0;
	for(i=0; i<tamanio_3; i++)
	{
	    suma_cuadrados=suma_cuadrados+(vector_3[i]-x)*(vector_3[i]-x);
	}
	resultado=suma_cuadrados/(tamanio_3-2);
	
	return resultado;
}
```
Esta opción imprime por pantalla los vectores del archivo numerados, de modo que el usuario puede fácilmente seleccionar la muestra cuya variabilidad desea conocer, para después realizar el cálculo, sumando el producto de la diferencia al cuadrado de cada dato menos la media y dividiendo el resultado por el número de datos menos 1 (añadiendo otro menos 1 dado que el primer dato es el nombre del grupo y su valor es 0).

