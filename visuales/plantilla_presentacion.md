# Plantilla de presentacion de resultados

Completa esta plantilla para preparar tu comunicacion visual.

## 1. Titulo del reto

Nombre del equipo: Los Analistas Rurales
Integrantes: Doralba Franco, Mallerli Quintana, Yesica Velez
Roles: Coordinador (Doralba), Programador (Mallerli), Tester (Yesica), Documentador (Mallerli), Disenador visual (Doralba), Vocero (Yesica)

## 2. Problema identificado

Se necesita analizar y comunicar los datos de produccion de leche y maiz de 8 fincas rurales durante 30 semanas. El equipo debe procesar los datos, corregir errores intencionales en los scripts, generar un reporte con resultados y crear un recurso visual que facilite la comprension de la informacion.

## 3. Datos utilizados

Se utilizo el archivo CSV `data/produccion_fincas.csv` con 1680 registros (30 semanas x 8 fincas x 7 dias) y 9 columnas: fecha, semana, finca, zona, responsable_equipo, litros_leche, kilos_maiz, calidad_dato y observacion.

## 4. Proceso realizado

Resume los pasos:

1. Abrimos el proyecto en VS Code.
2. Exploramos los datos con 01_explorar_datos.py para conocer las columnas reales.
3. Corregimos errores en 02_generar_resultados.py (4 errores: nombre archivo, columnas litros_leche/kilos_maiz, agrupacion por finca, creacion carpeta resultados).
4. Corregimos errores en 03_generar_grafico.py (2 errores: nombre archivo resumen_fincas.csv, columna litros_leche).
5. Generamos reporte de resultados en resultados/reporte_resultados.txt.
6. Generamos grafico de barras en resultados/grafico_produccion_leche.png.
7. Validamos el trabajo con 04_validar_trabajo.py.

## 5. Resultado principal

La produccion total registrada fue de 84,635.84 litros de leche y 276,469.90 kilos de maiz. La finca "Buena Vista" lidera la produccion de leche con 11,763.69 litros, seguida de "Monteverde" y "El Guadual". Todas las fincas tienen 210 registros cada una.

## 6. Recurso visual utilizado

Se utilizo un grafico de barras generado con matplotlib que muestra la produccion total de leche por cada finca. Este recurso visual permite comparar rapidamente el rendimiento entre fincas, identificando cual tiene mayor y menor produccion de forma intuitiva.

## 7. Errores y mejoras

Error 1: El script 02 buscaba el archivo "produccion_rural.csv" pero el archivo real se llama "produccion_fincas.csv". Se corrigio la ruta del archivo.
Error 2: El script 02 usaba la columna "litro_leche" (singular) pero la columna real se llama "litros_leche" (plural). Se corrigio el nombre.
Error 3: El script 02 usaba la columna "maiz_kg" pero la columna real se llama "kilos_maiz". Se corrigio el nombre.
Error 4: El script 02 agrupaba por "nombre_finca" pero la columna real se llama "finca". Se corrigio la agrupacion.
Error 5: El script 02 no creaba la carpeta "resultados" antes de guardar los archivos. Se agrego RESULTADOS_DIR.mkdir(parents=True, exist_ok=True).
Error 6: El script 03 buscaba el archivo "resumen_finca.csv" (sin 's') pero el archivo generado se llama "resumen_fincas.csv" (con 's'). Se corrigio la ruta.Error 7: El script 03 usaba la columna "total_litros" para ordenar, pero esa columna no existe en el resumen generado. Se cambio a "litros_leche" que es la columna real.

## 8. Conclusion

El equipo aprendio que la depuracion de codigo requiere leer atentamente los mensajes de error de Python, ya que indican exactamente que archivo o columna no existe. Tambien se comprendio la importancia de explorar los datos antes de escribir codigo para conocer los nombres reales de las columnas. Para la comunicacion de resultados, el grafico de barras resulto ser una herramienta visual efectiva que permite comparar rapidamente la produccion entre fincas.