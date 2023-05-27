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