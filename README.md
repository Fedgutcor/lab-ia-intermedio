# Laboratorio de IA · nivel intermedio

Recetas de **TensorFlow y Keras** listas para abrir en Google Colab, datos para practicar y una
plantilla para tu proyecto. No hace falta instalar nada.

**Guía del laboratorio:** https://ultragresion.com/clases/laboratorio-ia-intermedio/

## Cómo empezar

1. Elige una receta, pulsa **Abrir en Colab** e inicia sesión con tu cuenta de Google. Si Colab avisa que el notebook no es de Google, elige *Ejecutar de todos modos*.
2. En Colab: *Entorno de ejecución → Ejecutar todo*.
3. Busca la celda **«Cambia esto»**, modifica un valor y vuelve a ejecutar.

## Casos para tu proyecto

La plantilla de proyecto trae cuatro casos listos. Se elige uno escribiendo su nombre en `CASO` y se
ejecuta todo; el notebook cuenta el resultado en palabras simples.

| `CASO` | Dónde se usa | Para qué | El error que más cuesta |
|---|---|---|---|
| `"soporte"` | Soporte de una tienda en línea | Enviar cada mensaje a la cola que lo resuelve | Un problema de acceso a la cuenta en la cola equivocada |
| `"barrio"` | Atención de reportes de vecinos | Enviar cada reporte a la cuadrilla que lo arregla | Una fuga de agua que espera en otra cuadrilla |
| `"clinica"` | Línea de mensajes de un centro médico | Atender primero lo que no puede esperar | Una urgencia que cae en la cola de citas |
| `"avisos"` | Avisos que llegan al celular | Advertir antes de abrir un aviso sospechoso | Un aviso de estafa que pasa como normal |

## Recetas

| Notebook | Módulo | |
|---|---|---|
| [01 · Tu primera red neuronal con Keras](recetas/01_primera_red.ipynb) | M1 · Fundamentos de redes neuronales | [Abrir en Colab](https://colab.research.google.com/github/Fedgutcor/lab-ia-intermedio/blob/main/recetas/01_primera_red.ipynb) |
| [02 · Del texto a los números: clasificar mensajes](recetas/02_texto_a_numeros.ipynb) | M2 · Procesamiento de lenguaje natural | [Abrir en Colab](https://colab.research.google.com/github/Fedgutcor/lab-ia-intermedio/blob/main/recetas/02_texto_a_numeros.ipynb) |
| [03 · Transferencia y LoRA: adaptar sin empezar de cero](recetas/03_transferencia_y_lora.ipynb) | M3 · Ajuste fino y adaptación de modelos | [Abrir en Colab](https://colab.research.google.com/github/Fedgutcor/lab-ia-intermedio/blob/main/recetas/03_transferencia_y_lora.ipynb) |
| [04 · Evaluar, registrar, guardar y servir un modelo](recetas/04_evaluar_guardar_servir.ipynb) | M4 · Evaluación, versionado y despliegue | [Abrir en Colab](https://colab.research.google.com/github/Fedgutcor/lab-ia-intermedio/blob/main/recetas/04_evaluar_guardar_servir.ipynb) |
| [Plantilla de proyecto: de la pregunta a un modelo que se puede defender](proyecto/plantilla_proyecto.ipynb) | Proyecto | [Abrir en Colab](https://colab.research.google.com/github/Fedgutcor/lab-ia-intermedio/blob/main/proyecto/plantilla_proyecto.ipynb) |
| [Encuentro 1 · Usar un modelo que ya existe](encuentros/e01_usar_un_modelo_existente.ipynb) | Encuentro 1 | [Abrir en Colab](https://colab.research.google.com/github/Fedgutcor/lab-ia-intermedio/blob/main/encuentros/e01_usar_un_modelo_existente.ipynb) |
| [Encuentro 3 · Cómo se convierte el texto en números](encuentros/e03_texto_a_numeros.ipynb) | Encuentro 3 | [Abrir en Colab](https://colab.research.google.com/github/Fedgutcor/lab-ia-intermedio/blob/main/encuentros/e03_texto_a_numeros.ipynb) |

## Datos

Ver [`datos/LEEME.md`](datos/LEEME.md). El Encuentro 3 usa además la lista de palabras vacías de spaCy (licencia MIT). Las recetas también usan Fashion-MNIST (incluido en
Keras, licencia MIT) y `flower_photos` de TensorFlow (CC BY 2.0, fotógrafos listados en su
`LICENSE.txt`).

## Licencias

- Código de los notebooks: MIT (ver `LICENSE`).
- Textos y datos sintéticos: CC BY 4.0.
- Fotos del Encuentro 1: la licencia de cada una (ver [`imagenes/CREDITOS.md`](imagenes/CREDITOS.md)).
