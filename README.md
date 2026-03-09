El objetivo de este proyecto fue identificar los factores que más influyen en la Evasión/cancelación de clientes, poniendo en práctica modelos predictivos capaces de anticipar qué clientes presentan mayor probabilidad de evasión. 
A partir del análisis de las métricas obtenidas se proponen estrategias de retención para disminuir la pérdida de clientes.
Para este propósito se trabajó con un conjunto de datos de clientes de desde una base de datos ya trabajada anteriormente, esta base de datos corresponde a una empresa de telecomunicaciones, que incluye variables del servicio contratado, condiciones de facturación, cargos mensuales y acumulados.
Desarrollo
Primero se realizó una etapa de preparación, depuración y transformación de los datos, que incluyó:
•	Limpieza y revisión de inconsistencias
•	Renombrado de columnas para facilitar el análisis
•	Conversión de variables categóricas a formato numérico mediante One-Hot Encoding
•	Análisis de variable objetivo (Evasión)
Después se comprobó el balance de los datos y se aplicó SMOTE, para así comenzar con la fase de modelado, para ello una vez balanceados, se dividió el conjunto de datos en: 70% entrenamiento y 30% prueba.
Se usaron primeramente dos modelos, Logistic Regression  y Random Forest, al final use también XGBoost.
