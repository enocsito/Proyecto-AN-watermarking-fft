# Marcado de Agua Digital Ciego con FFT-2D y QIM

Proyecto final de **Análisis Numérico** — Universidad Centroamericana "José Simeón Cañas" (UCA)

Implementación de un sistema de marca de agua digital **ciego** en el dominio frecuencial, combinando la Transformada Rápida de Fourier bidimensional (FFT-2D) con Modulación de Índices de Cuantización (QIM). El sistema permite incrustar un logo binario en una imagen portadora de forma imperceptible, y recuperarlo posteriormente **sin acceder a la imagen original**.

---

## Archivos del repositorio

```
├── Proyecto_AN_MarcadoAgua_QIM_FFT.ipynb   # Notebook principal
├── lena_color_512.tif                       # Imagen portadora de prueba
├── plus_icon.jpg                            # Logo/marca de agua utilizado
├── requirements.txt                         # Dependencias del proyecto
└── README.md
```

---

## Requisitos

- Python 3.8 o superior
- Las dependencias listadas en `requirements.txt`

Instalar con:

```bash
pip install -r requirements.txt
```

---

## Cómo ejecutar

1. Clonar el repositorio:
```bash
git clone <url-del-repositorio>
cd <nombre-del-repositorio>
```

2. Instalar dependencias:
```bash
pip install -r requirements.txt
```

3. Abrir el notebook:
```bash
jupyter notebook Proyecto_AN_MarcadoAgua_QIM_FFT.ipynb
```

4. Ejecutar las celdas **en orden**, de la 1 a la 4. La Celda 3 genera el archivo `imagen_qim_con_logo.png` que la Celda 4 necesita para correr el oráculo.

---

## Descripción del sistema

El notebook está dividido en cuatro celdas con sus respectivas explicaciones en Markdown:

| Celda | Contenido |
|-------|-----------|
| 1 | Librerías y función auxiliar `calcular_metricas` (MSE/PSNR) |
| 2 | Algoritmos de incrustación (`incrustar_fft_ciego`) y extracción (`extraer_fft_ciego`) |
| 3 | Pipeline completo: cargar imágenes → incrustar → verificar → visualizar |
| 4 | Oráculo de auditoría: búsqueda por fuerza bruta del parámetro Δ oculto |

### Parámetro clave: Δ (delta)

El paso de cuantización `delta` es la única llave del sistema. Controla el equilibrio entre imperceptibilidad y robustez:

- **Δ muy bajo:** alta calidad visual, pero el ruido de truncamiento destruye la marca.
- **Δ muy alto:** extracción perfecta, pero la distorsión se vuelve visible.
- **Valor operativo usado:** `Δ = 5 000`, que garantiza BER = 0 % con PSNR ≈ 50 dB sobre la imagen de prueba.

---

## Autores

- Francisco Javier Martínez Donado
- Cristofer Enoc Melara Aldana
- Javier Alejandro Salamanca Reyes
- José Martín Luna Ramos
- Gabriel Andre Guerrero Rivas

Universidad Centroamericana "José Simeón Cañas" — Ingeniería Informática