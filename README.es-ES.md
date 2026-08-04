

# myXNLI - Corpus de Inferencia de Lenguaje Natural en Birmano (Myanmar)

La Inferencia de Lenguaje Natural (NLI) es una tarea de PLN (Procesamiento del Lenguaje Natural) que requiere reconocer si existe una implicación lógica o una contradicción entre dos enunciados en lenguaje natural, o la ausencia de estas. 

El [Corpus de Inferencia de Lenguaje Natural Multilingüe (XNLI)](https://github.com/facebookresearch/XNLI) ya proporciona datos de referencia para NLI en 15 idiomas adicionales. 
El corpus myXNLI extiende XNLI con el idioma birmano (Myanmar).

Para myXNLI, traducimos manualmente las 7.500 parejas de oraciones de los conjuntos de desarrollo y prueba en inglés de XNLI al birmano. Las etiquetas de NLI y Género de los conjuntos de desarrollo y prueba en inglés también se reutilizan para los conjuntos de datos en birmano.

El conjunto de datos también incluye los datos de entrenamiento de NLI en birmano, creados mediante traducción automática de los datos de entrenamiento de MultiNLI del inglés al birmano. Al igual que en XNLI, también reutilizamos las etiquetas existentes de NLI y Género para los datos de entrenamiento en inglés para la versión en birmano.

Además de los conjuntos de datos de desarrollo, prueba y entrenamiento de NLI, también agregamos traducciones al birmano al corpus paralelo de 15 idiomas de XNLI, para crear un corpus paralelo de 16 idiomas.

## Publicaciones

[Myanmar XNLI: Construcción de un Conjunto de Datos y Exploración de Enfoques de Recursos Limitados para la Inferencia de Lenguaje Natural en Birmano](https://arxiv.org/abs/2504.09645)

## Descargas
* Conjunto de Datos de Prueba de NLI en Birmano - 5010 registros [(tsv)](./output/my/my.genre.test.tsv)
* Conjunto de Datos de Validación de NLI en Birmano - 1490 registros [(tsv)](./output/my/my.genre.dev.tsv)
* Datos de Entrenamiento de NLI en Birmano - 392.702 registros [(tsv.gz)](./output/my/my.genre.train.tsv.gz)
* Corpus Paralelo en 16 Idiomas (ar, bg, de, el, en, es, fr, hi, my, ru, sw, th, tr, ur, vi, zh) [(tsv)](./output/my/myxnli.16way.tsv) 
* Conjunto de datos en HuggingFace [dataset](https://huggingface.co/datasets/akhtet/myXNLI)

Este conjunto de datos está licenciado bajo [Creative Commons Atribución-NoComercial](./LICENSE)

## Formato del Archivo NLI en Birmano

Oración 1 (Premisa) | Oración 2 (Hipótesis) | Etiqueta | Género
------------- | ------------- | ------------- | -------------
သင် ဒီမှာ‌နေစရာ မလိုပါဘူး။ | မင်း ထွက်သွားနိုင်တယ်။ | Entailment | face-to-face
You don’t have to stay there. | You can leave. ||
သင် ဒီမှာ‌နေစရာ မလိုပါဘူး။ | မင်း သွားချင်ရင် အိမ်ကို သွားနိုင်တယ်။ | Neutral | face-to-face
You don’t have to stay there. | You can go home if you want to. ||
သင် ဒီမှာ‌နေစရာ မလိုပါဘူး။ | မင်း အဲ့ဒီနေရာအတိအကျမှာ နေဖို့လိုတယ်။ | Contradiction | face-to-face
You don’t have to stay there. | You need to stay in that exact spot! ||

## Formato del Archivo de Traducción en Birmano

En la carpeta `translation`, hay 100 archivos, cada uno conteniendo 100 bloques. Cada bloque tiene un número de bloque, una oración en inglés y un marcador de posición para la Traducción al Birmano. A continuación se describe un ejemplo de entrada en un archivo de traducción.

```
114
We were watching something on TV.
ကျွန်တော်တို့ တီဗီမှာ တခုခု ကြည့်နေခဲ့သည်။
# REVIEW
# This is a comment explaining details about the problem.
```

La primera línea hace referencia al número de línea de la oración en inglés en el corpus XNLI. 

La segunda línea contiene la oración en inglés real que debe ser traducida.

La tercera línea está reservada para la traducción al birmano de la oración en inglés.

También se permiten líneas adicionales y opcionales para notas del traductor humano con un prefijo de carácter numeral (#). Esto es útil para marcar traducciones que requieren revisión o documentar cualquier observación realizada durante la traducción.

Por último, cada entrada en el archivo se separa por una línea en blanco seguida de otra entrada.

La revisión de la traducción se llevó a cabo en un repositorio de git privado, pero los archivos de traducción revisados finales han sido importados a este repositorio (myXNLI).

## Agradecimientos
Cada fase del desarrollo del conjunto de datos myXNLI fue contribuida por los siguientes voluntarios.

### Fase 1 - Equipo de Traducción Principal
* Aung Kyaw Htet
* Aye Mya Hlaing
* Hsu Myat Mo
* Win Pa Pa
* Yi Mon Shwe Sin

### Fase 1 - Equipo de Traducción Extendido
* Aye Nyein Mon
* Ei Myat Myat Noe
* Hay Mar Soe Naing
* Hnin Nandar Zaw
* Myint Myint Wai
* Wai Lai Lai Phyu
* Yadanar Oo
* Zaw Mee

### Fase 2 - Equipo de Revisión de Traducción
* Aung Kyaw Htet
* Htoo Htet Aung
* Junie Soe
* Thar Htet
* Thein Aung Tan
* Thidar Nwe
* Thiha Kyaw Zaw
* Yair Pike
* Yi Sandi Soe
* 2 freelancers con apoyo financiero de la Universidad Macquarie
  
 ### Reetiquetado de Muestras
* Htet Cho
* Lin Thurein Tun
* Thein Than Phyo
* Zay Ye Htut
