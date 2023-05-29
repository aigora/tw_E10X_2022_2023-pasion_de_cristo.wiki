# Procesamiento de datos de la generación mensual.

Nuestro programa se centra en dinamizar y facilitar el uso de los datos del fichero escogido, es un fichero simplificado que ha conseguido resolver 
algunos problemas planteados por la selección de un fichero mas complejo anteriormente, además de facilitar el uso de los datos se procede a utilizar los datos para cálculos estadísticos y como objetivo de visualización a través de matrices y vectores.

El código comienza por el desarrollo de un menú, en el caso del menú presente en nuestro programa nos hemos centrado en hacer que sea lo mas simple e intuitivo para el usuario generando submenús que permitan tener ordenadas las funciones del código, también contiene una salida y un espacio de ayuda que explica las funciones de cada apartado ,finalizando con la posibilidad de escribir una reseña del trabajo.

**Su estructura principal es la siguiente:** 




![Captura de pantalla 2023-05-29 200958](https://github.com/aigora/tw_E10X_2022_2023-pasion_de_cristo/assets/130755433/6e52bd4c-251b-4480-bf72-920d0ccb35e9)



- Menú principal
    - Menú de visualización.
        - Funciones de visualización 
    - Menú de operaciones (_principalmente estadísticas_)
        - Funciones matemáticas.
    - Salida
    - Menú de ayuda (_contiene en su mayoría definiciones y explicaciones de las funciones de las distintas partes del código_)


Cabe destacar que después de adentrarse en las funciones dentro del menú y ser ejecutadas se volverá al menú principal con el objetivo de dar una sensación de sencillez y facilidad a la hora de su uso, expuesto de manera simple, tras ejecutar una función se volverá al punto de partida, siempre y cuando no se busque salir del programa.

**Adentrándonos en el menú de visualización nos encontramos con las siguientes funciones:**




![Captura de pantalla 2023-05-29 201836](https://github.com/aigora/tw_E10X_2022_2023-pasion_de_cristo/assets/130755433/4212ac74-1a40-488c-a63d-ad184d201ebd)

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

    -Creación de una matriz y selección de vector

```
void MatrizArchivo(float vector[25]) {

   int numeroColumnas = 25;
    int numeroFilas = 18;
    char matrizDatos[18][25][800];
    char bufferFila[1024];
    FILE *archivo;
    archivo = fopen("Def.csv", "r");
    char elemento[80] = "";
    int letra = 0;
    int indiceLetra = 0;
    int filaOriginal = 0;
    int columnaActual = 0;
    int filaReal = 0;
    int Decimal = 0;
    numeroFilas += 4;
    int i = 0;
    int j = 0;
    int k = 0;
    /////////////////////////////////////////////////////////////////////////////////////////////7
    
    for (filaOriginal = 0; filaOriginal < numeroFilas; filaOriginal++) {
        columnaActual = 0;
        fgets(bufferFila, 1024, archivo);
        //printf("%s\n", bufferFila);
        indiceLetra = 0;
        letra = 0;
        
        for (letra = 0; bufferFila[letra] != '\n'; letra++) {
            if (bufferFila[letra] == '"') {
                Decimal = !Decimal;
                continue;
            }
            
            if (bufferFila[letra] == ',') {
                if (!Decimal) {
                    if (filaOriginal >= 4) {
                        filaReal = filaOriginal - 4;
                        
                        for (i = 0; elemento[i] != '\0'; i++) {
                            matrizDatos[filaReal][columnaActual][i] = elemento[i];
                        }
                        //printf("%s", matrizDatos[filaReal][columnaActual]);
                       // printf(" %i %i \nexito\n", filaReal, columnaActual);
                        columnaActual++;
                    }
                    indiceLetra = 0;
                } else {
                    elemento[indiceLetra] = '.';
                    indiceLetra++;
                   // printf("%s\n", elemento);
                    continue;
                }
                
                int j = 0;
                for (j = 0; elemento[j] != '\0'; j++) {
                    elemento[j] = '\0';
                }
            }
            
            if (bufferFila[letra] != ',') {
                if (columnaActual == 0) {
                    char letraCorregida;
                    switch (bufferFila[letra]) {
                        case 'á':
                            letraCorregida = 'a';
                            break;
                        case 'é':
                            letraCorregida = 'e';
                            break;
                        case 'í':
                            letraCorregida = 'i';
                            break;
                        case 'ó':
                            letraCorregida = 'o';
                            break;
                        case 'ú':
                            letraCorregida = 'u';
                            break;
                        case 'Á':
                            letraCorregida = 'A';
                            break;
                        case 'É':
                            letraCorregida = 'E';
                            break;
                        case 'Í':
                            letraCorregida = 'I';
                            break;
                        case 'Ó':
                            letraCorregida = 'O';
                            break;
                        case 'Ú':
                            letraCorregida = 'U';
                            break;
                        case 'ü':
                            letraCorregida = 'u';
                            break;
                        case 'Ü':
                            letraCorregida = 'U';
                            break;
                        default:
                            letraCorregida = bufferFila[letra];
                            break;
                    }
                    elemento[indiceLetra] = letraCorregida;
                                    } else {
                    elemento[indiceLetra] = bufferFila[letra];
                }
                indiceLetra++;
                //printf("%s\n", elemento);
            }
        }
        
        elemento[indiceLetra - 1] = '\0';
        
        if (filaOriginal >= 4) {
            for (k = 0; elemento[k] != '\0'; k++) {
                matrizDatos[filaReal][columnaActual][k] = elemento[k];
                elemento[k] = '\0';
            }
           // printf("%s", matrizDatos[filaReal][columnaActual]);
            //printf(" %i %i \n", filaReal, columnaActual);
            //printf("exito\n\n");
        }
    }
    
    
    for (i = 0; i < numeroFilas - 4; i++) {
        for (j = 0; j < numeroColumnas; j++) {
            //printf("%s ", matrizDatos[i][j]);
            //printf("%i %i\n", i, j);
        }
        //printf("\n");
    }
    
      //printf("\n\nImpresion de los datos limpios sin ningun simbolo ni error\n\n");
    for (i = 0; i < numeroFilas - 4; i++) {
        for (j = 0; j <numeroColumnas ; j++) {
            
            char *p = matrizDatos[i][j];
            while (*p != '\0') {
                if (*p < 32 || *p > 126) {
                    *p = ' '; // Reemplazar con un espacio en blanco
                }
                p++;
            }
            
            // Imprimir los datos limpios
            
            printf("%s ", matrizDatos[i][j]);
            printf("%i %i\n", i, j);
        }
        printf("\n");
    }
    
    //////////////////////////////////////////////////////////////////////////////

     matrizDatos[18][25][800];  // Matriz de datos
    
    int fila;  
    printf("\n Elige una fila de la matriz para crear un vector:\n");
    scanf("%i",&fila);
     vector[25];  //Almacena la fila
    
    extraerFila(matrizDatos, fila, vector);
    
    printf("Fila %d:\n", fila);
    imprimirVector(vector, 25); //los decimales cuentan con un leve error
    
    
    
    /////////////////////////////////////////////////////////////////////////////////
    
    fclose(archivo);}
```
La función que se muestra sobre este párrafo se encarga de crear una matriz de caracteres a partir de los datos del csv, adicionalmente, se permite seleccionar una fila de las 17 vigentes en la matriz y se forma un vector de datos _float_ que permite llevar a cabo operaciones mas simples y distintas funciones estadísticas que serán explicadas mas adelante. La función se encuentra llena de comprobaciones y la formación de cada carácter de la matriz que han sido camufladas como notas para no sobrecargar la terminal y facilitar al usuario la interpretación de los datos, cabe destacar que a la hora de sacar el vector, este cuenta con un pequeño error decimal.


    -Visualización de datos por tipo

```
typedef struct
{
	char nombre[40];
	float vector[24];
} datos;
```

```
datos todos[17] = {
	{"Hidraulica",4057.346783,4517.602492,3715.416012,2745.019022,2159.483245,2182.252545,2209.4646239999997,1883.2608030000001,1396.698883,1023.215446,1199.445532,2536.803672,2085.857451,1174.9701699999998,1764.806206,1782.053848,1922.3023759999999,1190.985484,1043.519078,972.977692,1153.775681,717.70239,1309.281418,2744.808065},
	{"Turbinacion bombeo",320.53138900000005,401.29321899999997,330.794555,153.67968,238.708927,105.706304,115.895307,159.688964,118.198104,232.112394,202.80659899999998,269.908819,215.637741,285.079947,273.84815299999997,336.712619,299.880038,270.92393,216.61759400000003,339.372152,304.810326,385.661431,361.66386700000004,485.359059},
	{"Nuclear",5199.740516,4358.515107,4833.065002,4197.33293,4373.250552,3684.377943,5119.328941,5151.337803,4890.618221,4748.364457000001,3562.2548070000003,3922.833452,5048.424951,4771.058269,4766.690052,4414.715447,4066.355361,4459.459166000001,5073.1524979999995,5122.0469299999995,4847.367123,4021.440771,4231.577244,5161.212451},
	{"Carbon",557.975979,176.26671900000002,242.138946,270.100026,331.93111300000004,473.579232,311.10233,319.182668,477.087202,527.419848,576.437576,719.9263739999999,709.9632190000001,568.629528,705.226125,691.004601,527.154558,833.22046,882.232497,819.592534,632.066719,380.972026,321.469754,693.672984},
	{"Motores diesel",203.759973,160.418085,173.283976,187.547789,178.36229999999998,206.220592,239.57681599999998,258.860338,256.964192,233.57056500000002,203.062243,215.79723800000002,210.125165,185.57552600000002,207.451789,205.100257,215.84438,224.847296,242.769547,245.673515,216.066723,202.310552,192.196854,200.24196799999999},
	{"Turbina de gas",28.766271,18.026130000000002,27.904377,24.553476999999997,24.916217,34.119217,40.565981,47.885346,71.402214,46.314807,30.058985,29.066882,34.446764,34.328002,38.861714,34.57236,42.307777,47.734021999999996,79.729885,85.527648,84.42261599999999,79.275334,47.409887000000005,48.856536},
	{"Turbina de vapor",116.282053,104.960847,100.75825900000001,70.652976,62.41677,33.486942000000006,66.13421000000001,99.64419000000001,113.21021300000001,112.484255,115.10902300000001,112.916219,117.429802,102.630663,114.410944,103.636366,86.849653,60.625902,73.213599,102.417012,110.95399099999999,118.59882,93.771169,122.69665499999999},
	{"Ciclo combinado",2729.183017,1544.065785,2151.091661,3384.471579,2444.871606,3658.878948,3718.134418,4047.368387,4943.197265,4407.05637,6317.636788,5154.143508,5898.394445,4671.261013,3873.2032000000004,3146.865903,3713.6394849999997,6478.937315,8460.459144999999,8082.027681,7704.900731,7066.859015,4672.406377,4368.592847},
	{"Hidroeolica",0.99317,1.226483,1.921443,0.835908,3.2270770000000004,3.002042,3.5782179999999997,2.663478,1.429314,1.8534549999999999,1.1397899999999999,1.227861,1.110916,1.482045,2.1263229999999997,1.752528,1.917174,2.44956,3.562943,3.517675,2.0750949999999997,1.350072,1.1694090000000001,0.367104},
	{"Eolica",7101.249123,6294.982856,5606.818805,4095.800569,4785.695033,3684.170619,4284.090513,3747.238495,3234.274816,4359.563921,6421.739529,6910.032613,5414.777160000001,4712.962772,6528.440466,5655.806361,4687.64999,3807.180833,4566.002106,4258.846638,4191.189274,5099.919318,6682.534764,5570.2825920000005},
	{"Solar fotovoltaica",848.4030740000001,973.686902,1688.757265,1665.571492,2388.831852,2325.571729,2617.534056,2395.8309,1927.916611,1777.274811,1347.957356,1023.70725,1569.2916839999998,1693.011465,1455.368818,2581.307811,3380.729182,3215.923445,3381.1566589999998,3239.672293,2693.50188,2005.3213540000002,1533.099321,1115.958},
	{"Solar termica",102.634029,138.18132699999998,355.01542700000005,266.787519,645.5974570000001,655.361716,828.492494,661.4451019999999,447.444657,328.182894,172.42624600000002,103.956001,170.978835,208.192368,120.56837399999999,412.77761,621.247495,534.185927,667.2357830000001,619.95899,437.343279,166.240105,104.768426,59.778183},
	{"Otras renovables",390.590396,365.191889,359.459071,392.274795,390.93192700000003,358.010046,352.713786,410.590237,396.278098,433.04749400000003,434.361576,436.423907,428.663218,374.913003,423.887477,430.376969,397.335983,415.748786,409.34559499999995,383.442347,341.437356,366.964524,364.536652,319.642072},
	{"Cogeneracion",2405.236806,1838.16573,2253.823616,2193.285205,2206.3288620000003,2181.2767940000003,2243.226356,2106.285519,2166.255198,2147.907197,2173.751719,2175.103528,2147.921609,2119.152721,2217.055737,1709.641446,1870.643862,1467.3834920000002,1053.7381990000001,779.410997,739.19081,1102.000335,1453.363695,1098.167328},
	{"Residuos no renovables",182.93208900000002,172.740345,184.342436,178.093968,177.333071,198.273452,205.014809,212.202012,179.817184,187.508,179.26082,181.223116,169.946929,144.54671599999998,183.995605,171.926116,170.585177,155.903954,181.020454,164.769537,139.77665599999997,155.069311,127.558061,134.66801500000003},
	{"Residuos renovables",59.850282,69.06586800000001,72.598535,74.357494,59.595065999999996,79.50385,81.91575,81.751572,68.076048,68.765996,80.249832,82.210439,79.365292,72.930818,82.06925100000001,72.848577,79.964147,76.946932,75.73252099999999,65.48815,59.668639000000006,71.884421,67.535659,73.273156},
	{"Generacion total",24305.47495,21134.389784,22097.189386,19900.364428999997,20471.481075,19863.791971000002,22436.768607999995,21585.235814,20688.868220000004,20634.64191,23017.698420999997,23875.280879,24302.335181000002,21120.725026,22758.010234000005,21751.098819,22084.406638,23242.456503999998,26409.488103,25284.741791,23658.546898999994,21941.569779,21564.342557,22197.577015}
	};
```

La visualización de datos por tipo se encarga de corregir un pequeño error que se comete al aplicar la vectorización por la matriz, al sacar un vector de la matriz el primer termino numérico será un 0 reemplazando así al titulo de la fila de datos del csv., a través del uso de un vector de estructuras conseguimos sacar los vectores obliterando ese 0 adicional e introduciendo el titulo de cada fila en los vectores como caracteres, hemos considerado importante el implementar distintas funciones para vectorizar debido a la gran diferencia que resulta la programación de cada una de ellas junto a la búsqueda de conseguir la mayor eficacia con un numero de errores lo mas pequeño posible.

    -Generacion de vectores completa por fila de matriz

```
printf("\nImpresión de los vectores:\n");
    for (i = 0; i < numeroFilas - 4; i++) {
        float vector[25];
        extraerFila(matrizDatos, i, vector);
        printf("Fila %d:\n", i);
        imprimirVector(vector, 25);
    }
```

 Desarrollamos una variante del vector sacado de la matriz aplicando un bucle para extraer los 17 vectores que conforman las filas de la matriz, cuenta con el mismo código que la función _MatrizArchivo_ exceptuando el pequeño fragmento mostrado encargado de desarrollar los vectores.

    -Ordenar un vector escogido de mayor a menor.

```
void ordenar_mayor_a_menor(float vector[], int longitud) 
  {
    int i, j;
    float temp;

    for (i = 1; i < longitud ; i++) {
        for (j = 1; j < longitud - i ; j++) {
            if (vector[j] < vector[j + 1]) {
                temp = vector[j];
                vector[j] = vector[j + 1];
                vector[j + 1] = temp;
            }
        }
    }
  }
```

Para terminar con el menú de visualización encontramos una ordenación del vector de mayor a menor hecha a partir de una función desarrollada en clase.

**Seleccionando el menú de operaciones, las opciones disponibles son:**



![Captura de pantalla 2023-05-29 202800](https://github.com/aigora/tw_E10X_2022_2023-pasion_de_cristo/assets/130755433/c1133c0d-fa72-450e-b10b-9132aeeec051)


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

    -Máximo y mínimo

```
float encontrarMaximo(float vector[], int longitud) {
    float maximo = vector[0];  // Suponemos que el primer elemento es el máximo inicialmente
    
    int i;
    for ( i = 1; i < longitud; i++) {
        if (vector[i] > maximo) {
            maximo = vector[i];  // Actualizamos el máximo si encontramos un valor mayor
        }
    }
    
    return maximo;
}
```

```
float encontrarMinimo(float vector[], int longitud) {
    float minimo = vector[0];  // Suponemos que el primer elemento es el mínimo inicialmente
    int i;
    
      for (i = 1; i < longitud; i++) {
        if (vector[i] != 0 && (vector[i] < minimo || minimo == 0)) {
            minimo = vector[i];  // Actualizamos el mínimo si encontramos un valor menor y no es cero
        }
    }
    
    return minimo;
}
```

Las funciones encargadas del máximo y el mínimo escogen el valor numérico mas grande y el mas pequeño de un mismo vector, al implementarlo dentro del menú mostramos por la terminal el vector junto sus dos valores mencionados. 

    -Mediana 

```
int posicion_mediana = longitud / 2;
    // Si la longitud del vector es impar, la mediana es el valor en la posición del medio
    if (longitud % 2 != 0) 
	{
        return vector[posicion_mediana];
    }
    // Si la longitud del vector es par, la mediana es el promedio de los dos valores del medio
    else 
	{
        float valor_medio_1 = vector[posicion_mediana - 1];
        float valor_medio_2 = vector[posicion_mediana];
        return (valor_medio_1 + valor_medio_2) / 2.0;
    }
  }
```
Esta función lleva a cabo el calculo de la mediana, definida como el valor de la variable de posición central en un conjunto de datos ordenados. 

    -Incremento en porcentaje del vector escogido.

```
float incremento_en_porcentaje(float vector[], int longitud)
  {
	float incremento = vector[longitud-1] - vector[1];
	float incremento_porcentaje = (incremento/vector[1])*100;
	return incremento_porcentaje;
  }		
  float valor_absoluto(float numero) 
  {
    if (numero < 0)
	{
        return -numero;
    } 
	else
	{
        return numero;
    }
  }
```
Concluyendo con el menú de operaciones hemos creado una función encargada de calcular el incremento en porcentaje entre el primer elemento numérico y el ultimo del vector seleccionado, cuenta con otra función desarrollada por la necesidad de utilizar el valor absoluto.

## Fichero. 

Al plantear el trabajo nos decidimos por un fichero que trataba en exclusiva datos hidráulicos a lo largo de los años, pero nos encontramos con muchas dificultades para extraer los datos del fichero, asi que al final seleccionamos un fichero simplificado de generación mensual. 

  
![Captura de pantalla 2023-05-28 194634](https://github.com/aigora/tw_E10X_2022_2023-pasion_de_cristo/assets/130755433/98d50312-60e6-4c21-825c-60bddb5fe6a1)


![Captura de pantalla 2023-05-28 194709](https://github.com/aigora/tw_E10X_2022_2023-pasion_de_cristo/assets/130755433/8fbff0bc-7b7b-4685-8bb5-2224e4f3baa5)

La separación exclusiva por comas y la ocupación de una sola caja de excel por fila facilita en gran medida la extracción de datos , esto lo pudimos notar al desarrollar la _Visualización del csv_, la función requería contar y analizar las cajas, posteriormente al cambiar a este fichero comprobamos si la función seguía rindiendo positivamente.

(_Fichero anteriormente utilizado_)


![Captura de pantalla 2023-05-28 195347](https://github.com/aigora/tw_E10X_2022_2023-pasion_de_cristo/assets/130755433/11e8f069-bfb3-4f3e-85d2-897c736da72e)

## Comparación del resultado con los primeros esbozos del trabajo.

En principio iba a ser un trabajo exclusivamente hidráulico que se quería centrar en las operaciones estadísticas y los resultados numéricos, pero conforme iba tomando forma empezaba a destacar la visualización de datos, las distintas maneras de organizar, extraer y mostrar los datos del fichero, ya fueran como datos _float_, caracteres o junto al desarrollo de matrices y vectores de estructura.

Puede parecer algo monótono o simple pero la complejidad se encuentra en las distintas maneras de llegar al mismo objetivo junto con las características que conlleva cada método. El menú no ha variado mucho respecto a los prototipos iniciales,  hemos intentado crear el mas sencillo y dinámico para el usuario pero a la vez permite una ramificación que parte de un mismo punto. La división de la mayoría del trabajo en numerosas funciones hace que el menú no quede demasiado tosco o denso, dejando las mayores dificultades del código ordenadas y simplificadas para su comprensión. 

Como aportación adicional, desarrollamos un pequeño apartado de ayuda encargado de definir los términos importantes y de explicar cada función anteriormente tratada de manera breve y además, se puede escribir una reseña del trabajo que será guardada en un fichero, estos dos puntos le dan un toque de originalidad . 