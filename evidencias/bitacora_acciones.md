# Bitacora de acciones - Semana 15

Nombre(s): Doralba Franco, Mallerli Quintana, Yesica
Fecha: 19/06/2026
Entorno utilizado: VS Code + Python 3.13.7 + Windows 11

| Nº | Accion realizada | Comando usado | Resultado obtenido | Error encontrado | Ajuste aplicado | Evidencia |
|--:|:--|:--|:--|:--|:--|:--|
| 1 | Abrir proyecto en VS Code | No aplica | Proyecto abierto correctamente | Ninguno | No aplica | Captura 1 |
| 2 | Verificar Python | python --version | Python 3.13.7 | Ninguno | No aplica | Captura 2 |
| 3 | Instalar dependencias | pip install -r requirements.txt | pandas y matplotlib ya instalados | Ninguno | No aplica | Captura 3 |
| 4 | Verificar entorno | python src/00_verificar_entorno.py | Python, pandas y matplotlib OK | Ninguno | No aplica | Captura 4 |
| 5 | Explorar datos | python src/01_explorar_datos.py | CSV cargado (1680 filas, 9 columnas) | Ninguno | No aplica | Captura 5 |
| 6 | Generar resultados | python src/02_generar_resultados.py | FileNotFoundError: no existe 'produccion_rural.csv' | Error 1: nombre de archivo incorrecto (produccion_rural.csv en vez de produccion_fincas.csv) | Cambiado a "produccion_fincas.csv" | Captura 6 |
| 7 | Generar resultados (2do intento) | python src/02_generar_resultados.py | KeyError: 'litro_leche' | Error 2: columna 'litro_leche' no existe, la real es 'litros_leche' | Cambiado a df["litros_leche"].sum() | Captura 7 |
| 8 | Generar resultados (3er intento) | python src/02_generar_resultados.py | KeyError: 'maiz_kg' | Error 3: columna 'maiz_kg' no existe, la real es 'kilos_maiz' | Cambiado a df["kilos_maiz"].sum() | Captura 8 |
| 9 | Generar resultados (4to intento) | python src/02_generar_resultados.py | KeyError: 'nombre_finca' | Error 4: columna de agrupacion incorrecta, la real es 'finca' | Cambiado a df.groupby("finca") | Captura 9 |
| 10 | Generar resultados (5to intento) | python src/02_generar_resultados.py | FileNotFoundError: carpeta 'resultados' no existe | Error 5: falta crear la carpeta resultados antes de guardar | Agregado RESULTADOS_DIR.mkdir(parents=True, exist_ok=True) | Captura 10 |
| 11 | Generar grafico | python src/03_generar_grafico.py | FileNotFoundError: no existe 'resumen_finca.csv' | Error 6: nombre de archivo incorrecto (resumen_finca.csv en vez de resumen_fincas.csv) | Cambiado a "resumen_fincas.csv" | Captura 11 |
| 12 | Generar grafico (2do intento) | python src/03_generar_grafico.py | KeyError: 'total_litros' | Error 7: columna 'total_litros' no existe en el resumen, la real es 'litros_leche' | Cambiado a sort_values("litros_leche") | Captura 12 |
| 13 | Validar trabajo | python src/04_validar_trabajo.py | Laboratorio completado correctamente | Ninguno | No aplica | Captura 13 |

## Reflexion tecnica breve

Que aprendiste sobre depuracion, trabajo colaborativo y comunicacion de resultados?

Aprendimos la importancia de leer los mensajes de error con atencion, ya que cada error de Python (FileNotFoundError, KeyError) indica exactamente que archivo o columna no existe. Tambien aprendimos a usar el script de exploracion (01_explorar_datos.py) para conocer los nombres reales de columnas antes de escribir codigo. En trabajo colaborativo, es clave documentar cada error y su solucion para que todo el equipo entienda los cambios realizados. Para la comunicacion de resultados, el grafico de barras generado permite visualizar rapidamente que finca tuvo mayor produccion de leche.
