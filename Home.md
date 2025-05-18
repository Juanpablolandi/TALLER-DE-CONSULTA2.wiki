# HILOS VIRTUALES
## ¿Qué son los Hilos Virtuales?

Los **hilos virtuales**, introducidos significativamente en Java 21 y ya disponibles en Java 23, representan un paradigma moderno para la gestión de la **concurrencia** en aplicaciones Java. A diferencia de los tradicionales **hilos de plataforma**, los hilos virtuales son intrínsecamente **ligeros** y no mantienen una correspondencia directa con los hilos del sistema operativo.

En esencia, un hilo virtual sigue ejecutando código en un hilo del sistema operativo (denominado **hilo portador** o **carrier thread**). Sin embargo, la magia ocurre cuando el código dentro de un hilo virtual invoca una operación de **E/S bloqueante**. En este punto, el entorno de ejecución de Java **suspende** el hilo virtual, permitiendo que el hilo portador asociado sirva a otros hilos virtuales. Una vez que la operación de E/S se completa, el hilo virtual se **reanuda** en cualquier hilo portador disponible.

Esta desconexión entre el hilo virtual y el hilo del sistema operativo permite la creación de un número **masivamente superior** de hilos concurrentes, lo que se traduce en una **mejora sustancial** en el rendimiento y la **escalabilidad**, especialmente en aplicaciones con una alta carga de operaciones de entrada/salida.
## Ventajas de utilizar hilos virtuales

**Ligereza y escalabilidad:**
Los hilos virtuales son mucho más ligeros que los hilos de plataforma, lo que permite crear un gran número de ellos sin afectar el rendimiento. Esto facilita la escalabilidad de las aplicaciones, permitiendo procesar muchas solicitudes simultáneamente.

**Simplificación de la programación concurrente:**
Los hilos virtuales permiten escribir código síncrono que se ejecuta sobre hilos virtuales, lo que simplifica la programación concurrente y reduce la necesidad de utilizar patrones de programación asíncronos complejos.

**Mejor utilización de recursos:**
Los hilos virtuales evitan que los hilos de plataforma se bloqueen durante las operaciones de E/S, lo que mejora la eficiencia en el uso de los recursos. 

**Rendimiento y latencia mejorados:**
Al poder procesar más solicitudes concurrentes y reducir la latencia de las operaciones de E/S, los hilos virtuales mejoran significativamente el rendimiento de las aplicaciones. 

**Facilidad de manejo:**
Los hilos virtuales se integran bien con las API de concurrencia existentes en Java y son fáciles de usar, gestionar y depurar. 

**Reducción de sobrecarga:**
Los hilos virtuales tienen una sobrecarga mucho menor que los hilos nativos, tanto en términos de consumo de memoria como de tiempo de creación y cambio de contexto. 

## Diferencia entre los hilos virtuales y los hilos de plataforma

Aquí podremos observar algunas de las diferencias más clave entre los hilos de plataforma y los hilos virtuales

| Característica         | Hilos de Plataforma                                    | Hilos Virtuales                                       |
| :--------------------- | :--------------------------------------------------- | :------------------------------------------------------ |
| **Vinculación** | Directamente vinculados a hilos del sistema operativo (uno a uno). | No vinculados directamente; muchos hilos virtuales pueden multiplexarse en pocos hilos portadores. |
| **Cantidad** | Limitada por los recursos del sistema operativo (memoria, núcleos). | Permiten una **cantidad mucho mayor** (potencialmente millones) debido a su bajo consumo de recursos. |
| **Uso Primario** | Óptimos para tareas con **uso intensivo de CPU** y para mantener la capacidad de respuesta de la interfaz de usuario. | **Ideales para tareas bloqueantes**, como operaciones de red, acceso a bases de datos y lectura/escritura de archivos. |
| **Rendimiento (Overhead)** | La creación y gestión pueden ser relativamente **costosas** en términos de recursos del sistema. | **Mucho más ligeros** en su creación y gestión, lo que reduce la sobrecarga. |
| **Gestión** | Gestionados principalmente por el **sistema operativo**. | Gestionados principalmente por la **Máquina Virtual de Java (JVM)**. |
| **Tamaño de Memoria** | Típicamente alrededor de **1MB** por hilo.             | Alrededor de **unos pocos kilobytes (KB)** por hilo.   |

## Ejemplos en código

La API para trabajar con hilos virtuales es intuitiva y se integra bien con las construcciones de concurrencia existentes en Java.

### Creación Básica

```java
// Iniciar un hilo virtual directamente
Thread.startVirtualThread(() -> {
    System.out.println("Ejecutando código en un hilo virtual.");
});

// Usando el constructor Thread.ofVirtual()
Thread.ofVirtual().start(() -> {
    System.out.println("Otro hilo virtual en acción.");
});
```
### Interfaz
El ExecutorService es una interfaz clave para gestionar grupos de hilos. Java 21 introdujo un nuevo tipo de executor diseñado específicamente para hilos virtuales: Executors.newVirtualThreadPerTaskExecutor().
```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class VirtualThreadExecutorExample {
    public static void main(String[] args) {
        try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 0; i < 10; i++) {
                final int taskNumber = i;
                executor.submit(() -> {
                    System.out.println("Tarea " + taskNumber + " ejecutada en el hilo: " + Thread.currentThread());
                    // Simular una operación bloqueante
                    try {
                        Thread.sleep(100);
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                    }
                });
            }
        } // El executor se cierra automáticamente al salir del bloque try-with-resources
    }
}
```
### COMPROBACIÓN
Al igual se pude comprobar si un hilo es virtual o no con algunas sentencias como las que se indicarán a continuación
```java
boolean esHiloVirtual = Thread.currentThread().isVirtual();
System.out.println("¿El hilo actual es virtual? " + esHiloVirtual);
```