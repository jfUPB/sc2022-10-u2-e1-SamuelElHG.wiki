Nos piden que hagamos el input del tamaño de 2 arreglos, sus valores, y que se compare los valores iguales y que se expresen en un tercer arreglo.
Para ello debemos primero recibir los inputs de los arreglos, primero su tamaño luego sus valores, luego necesitamos definir el tamaño del ùltimo arreglo, para ello sabemos que su tamaño no puede superar el tamaño del menor de los arreglos, los comparamos y definimos su tamaño.
Luego vamos comparando los arreglos en un ciclo for doble para recorrerlos e ir viendo cuàles valores son iguales, eso lo guardamos en otro vector que vaya teniendo esos valores. Cuando terminemos de compararlos, vamos al vector de salida y lo llenamos.
Podemos ser màs precisos e ir contando los valores que son iguales, para que ese sea el tamaño del vector de salida

void arrayCommon(struct array *arrIn1, struct array *arrIn2, struct array *arrOut)
{
 int size;
    arrOut->size = 0;                       //aquì viene crear el arreglo de salida, que no sabemos que tamaño tiene,
                                            //lo que sì sabemos es que su largo no puede ser mayor al arreglo de entrada màs corto.
                                            //os comparamos y colocamos en la variable size el valor del tamaño del arreglo màs corto
    if(arrIn1->size>arrIn2->size)
    {
        size = arrIn2->size;
    }
    else if(arrIn2->size>=arrIn1->size)
    {
        size = arrIn1->size;
    }

    

    int iguales[size];                      //ya que si un valor no es inicializado en este lenguaje, toma valores aleatorios, inicializamos todos
                                            //los valores del vector que usaremos para guardar los nùmeros iguales en -1
                                            //ya que los inputs seràn solo valores enteros positivos
    for (int i = 0; i < size; i++){
        iguales[i]=-1;
    }

    

    int contador=0;

    for(int i=0; i<arrIn1->size;i++){
        for(int j=0; j<arrIn2->size;j++){               //aquì llega la comparaciòn, recorremos los arreglos con un ciclo for doble, y comparamos los valores
                                                        //si la comparaciòn de valores da igual, el valor de cualquiera de los 2 arreglos se guarda en el 
                                                        //arreglo
            if(arrIn1->pdata[i]==arrIn2->pdata[j]) 
            {
                int boolean = 0;
                for (int k = 0; k < size; k++){
                    if(arrIn1->pdata[i] == iguales[k])
                    {
                        k = size;
                        boolean = 1;
                    }
                }
                if (boolean == 0)
                {
                    iguales[contador] = arrIn2->pdata[j];
                    contador++;                             //aquì el arreglo de salida va aumentando su tamaño cada vez que hay un valor igual
                    arrOut->size ++;
                }
            }
        }
    }  
    
    arrOut->pdata = malloc(sizeof(int)*arrOut->size); 

    for (int i = 0; i < arrOut->size; i++)
    {
        *(arrOut->pdata+i) = iguales[i];                //le damos los valores del vector que guardaba los iguales al vector de salida
                                                        //no corremos el riesgo de pasarnos ya que el contador llegarà hasta el valor del tamaño del arreglo de salida
                                                        //que fue subiendo segùn tenìamos valores iguales en el ciclo de màs arriba
    }
}