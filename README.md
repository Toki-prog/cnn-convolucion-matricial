# Transformaciones matriciales en una Red Neuronal Convolucional (CNN)

Implementación desde cero, usando solo **NumPy**, de las operaciones matriciales básicas de una CNN: convolución 2D, activación ReLU y Max Pooling. El objetivo es mostrar paso a paso, con visualizaciones, cómo una imagen se transforma al pasar por estas capas.

## Resultado

![Transformaciones matriciales en una CNN](images/resultado.png)

## ¿Qué hace el proyecto?

Se parte de una imagen de 8x8 con un borde vertical (mitad blanca, mitad negra) y se aplica el siguiente proceso:

| Paso | Operación | Tamaño de salida |
|------|-----------|------------------|
| 1 | Imagen original | 8x8 |
| 2 | Kernel de Sobel (detector de bordes verticales) | 3x3 |
| 3 | Convolución 2D + ReLU | 6x6 |
| 4 | Max Pooling (ventana 2x2) | 3x3 |

El filtro de Sobel responde con valor máximo (1020) justo donde está el borde, y es cero en las zonas uniformes. Max Pooling reduce el tamaño conservando esa respuesta.

## Funciones principales

- `aplicar_convolucion(imagen, kernel)`: convolución 2D sin padding (stride 1). Tamaño de salida: `(alto - alto_k + 1, ancho - ancho_k + 1)`.
- `max_pooling(matriz, tamano_pool=2)`: reduce la matriz tomando el máximo de cada bloque.
- `dibujar_matriz(ax, matriz, titulo, ...)`: dibuja la matriz con cuadrícula y los valores en cada celda.

## Estructura del repositorio

```
.
├── notebooks/
│   └── cnn.ipynb        # Código y resultados
├── images/
│   └── resultado.png    # Visualización final
├── requirements.txt
├── LICENSE
└── README.md
```

## Cómo ejecutarlo

1. Clona el repositorio:
   ```bash
   git clone https://github.com/TU-USUARIO/cnn-convolucion-matricial.git
   cd cnn-convolucion-matricial
   ```
2. Instala las dependencias:
   ```bash
   pip install -r requirements.txt
   ```
3. Abre el notebook:
   ```bash
   jupyter notebook notebooks/cnn.ipynb
   ```

También puedes abrirlo directamente en GitHub: el notebook se visualiza sin instalar nada.

## Tecnologías

- Python 3
- NumPy
- Matplotlib
- Jupyter Notebook

## Autor

**Juan Antonio Perez Crespo**
tokinoperezcrespo@gmail.com

## Licencia

Distribuido bajo la licencia MIT. Consulta el archivo [LICENSE](LICENSE) para más información.
