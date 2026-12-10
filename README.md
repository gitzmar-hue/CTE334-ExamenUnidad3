# Rios Geoproceso (plugin de QGIS)

Plugin de QGIS que automatiza el geoprocesamiento de la red hídrica
(Examen Unidad III, CTE 334 - Desarrollo de Aplicaciones SIG, UNAH).

## Qué hace
1. Recorta (clip) la capa de red hídrica con la capa de un departamento.
2. Separa la red por tipo: Primaria (1), Secundaria (2) y Terciaria (3).
3. Aplica buffers de 100 m (primaria), 50 m (secundaria) y 20 m (terciaria).

Todas las capas generadas se guardan en memoria (`TEMPORARY_OUTPUT`).

## Uso
1. Carga `Red_Hidrica_HN` y `Limite_Departamental_HN`.
2. Selecciona un departamento en la capa de límites (o filtra la capa).
3. Abre **Vector > Rios Geoproceso**.
4. Elige la capa de entrada (líneas) y la capa de corte (polígonos).
5. Presiona **Aceptar**.

## Instalación
Copia la carpeta `rios_geoproceso` en:
`C:\Users\<usuario>\AppData\Roaming\QGIS\QGIS3\profiles\default\python\plugins`
y actívalo en **Complementos > Administrar e instalar complementos**.

## Requisitos
QGIS 3.44 o superior. La capa de red hídrica debe tener el campo `Codigo`
(1 = Primaria, 2 = Secundaria, 3 = Terciaria).

## Capturas

Ventana del plugin:

![Ventana del plugin](ventana.jpg)

Resultado del proceso:

![Resultado](resultados.jpg)

## Autora
Gitzy Andrade