# Reflexion colaborativa

**¿Como se organizo el equipo?**

El equipo se organizo asignando roles segun las fortalezas de cada integrante: Doralba Franco asumio los roles de Coordinadora, Tester y Disenadora visual, mientras que Mallerli Quintana tomo los roles de Programadora, Documentadora y Vocera. Trabajamos de forma coordinada siguiendo la guia de estudio paso a paso: primero exploramos los datos, luego ejecutamos los scripts, identificamos los errores, los corregimos y finalmente documentamos todo el proceso.

**¿Que error fue mas importante corregir?**

El error mas importante fue la ruta del archivo CSV en `02_generar_resultados.py`. El script buscaba `produccion_rural.csv` pero el archivo real se llama `produccion_fincas.csv`. Este error impedia por completo la ejecucion del script y no se podia generar ningun resultado sin corregirlo. Ademas, al resolverlo nos dimos cuenta de que siempre debemos verificar los nombres reales de los archivos antes de escribir el codigo.

**¿Que recurso visual ayudo mas a comunicar los resultados?**

El grafico de barras de produccion de leche por finca (`grafico_produccion_leche.png`) fue el recurso mas util. Permite comparar visualmente cual finca produce mas leche de forma inmediata, sin necesidad de revisar numeros en una tabla. "Buena Vista" destaca como la de mayor produccion y "La Esperanza" como la de menor, algo que se identifica en segundos al ver el grafico.

**¿Que aprendiste sobre explicar resultados tecnicos a otras personas?**

Aprendi que los resultados tecnicos deben ir acompanados de recursos visuales para que sean comprensibles. Un reporte con solo numeros puede ser dificil de interpretar, pero un grafico de barras bien etiquetado permite que cualquier persona entienda rapidamente las diferencias de produccion entre fincas.

**¿Como podrias aplicar este aprendizaje en otro proyecto?**

Este aprendizaje se puede aplicar en cualquier proyecto que involucre analisis de datos: siempre explorar los datos primero, documentar cada error y su solucion, y usar graficos para comunicar los hallazgos de forma clara y visual.