# Datos del laboratorio

Datos **sintéticos**: generados por combinación de frases, con la etiqueta correcta conocida
(verdad de terreno). No contienen datos de personas.

| Archivo | Filas | Columnas | Para qué |
|---|---|---|---|
| `mensajes_soporte.csv` | 900 | `id`, `mensaje`, `motivo`, `dificultad`, `alternativa`, `frase`, `grupo` | Clasificar mensajes de soporte en 4 motivos |
| `opiniones.csv` | 700 | `id`, `opinion`, `sentimiento`, `dificultad`, `frase`, `grupo` | Clasificar opiniones como positivas o negativas |
| `reportes_barrio.csv` | 800 | `id`, `reporte`, `area`, `dificultad`, `alternativa`, `frase`, `grupo` | Enviar cada reporte de vecinos al área que lo atiende (4 áreas con cantidades parecidas) |
| `mensajes_clinica.csv` | 800 | `id`, `mensaje`, `tipo`, `dificultad`, `alternativa`, `frase`, `grupo` | Separar los mensajes urgentes de un centro médico (4 tipos; «urgencia» es la menos frecuente) |
| `avisos_sospechosos.csv` | 700 | `id`, `aviso`, `clase`, `dificultad`, `alternativa`, `frase`, `grupo` | Advertir sobre avisos sospechosos en el celular (2 clases; la mayoría son legítimos) |

Los tres últimos, junto con `mensajes_soporte.csv`, son los casos que la plantilla de proyecto trae para
elegir. Cada uno responde a una situación distinta: dónde se usa, para qué decisión y cuál es el
error que más cuesta.

## Columnas para partir bien los datos

- `grupo`: casi-duplicados (el mismo mensaje con otro saludo, otro producto o sin tildes).
- `frase`: la intención o frase principal. **Partir por `frase` es la prueba más exigente**: la
  prueba trae formas de decir las cosas que el modelo nunca vio.

Partir por fila deja casi-duplicados a los dos lados y da resultados demasiado optimistas.

## Casos difíciles

`dificultad` marca los mensajes con **negación** («No quiero devolver nada, solo saber cuándo
llega el pedido»), los **ambiguos** (con `alternativa`: otra etiqueta razonable), en opiniones
la **ironía** y, en los avisos, los **engañosos**: avisos legítimos que suenan alarmantes y avisos
sospechosos que suenan tranquilos.

## Límites

Son frases generadas: el vocabulario es más limitado que el de mensajes reales. Un resultado
alto con estos datos no garantiza el mismo resultado con datos de una organización.

Carga en una línea:

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/Fedgutcor/lab-ia-intermedio/main/datos/mensajes_soporte.csv")
```
