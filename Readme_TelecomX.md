Proyecto : Análisis de renuncia de clientes 
Empresa : Telecom X

Se realizará la limpieza y análisis de datos proporcionado por la empresa para entender los factores que influyen en la renuncia de clientes

Descripción:
   El proyecto será dividido en las siguientes partes:

- Limpieza y Tratamiento de Datos
- Análisis Exploratorio de Datos
- Conclusiones e Insights
- Recomendaciones

Enlace de archivos:
'https://raw.githubusercontent.com/alura-cursos/challenge2-data-science-LATAM/refs/heads/main/TelecomX_Data.json'

Tecnologias
Para realizar este proyecto se utilizaran las siguientes tecnologias:

- Python
- Notebook electronico de Google Colab
- Libreria Pandas
- Libreria Matplotlib.pyplot
- Libreria Seaborn

Cronograma del trabajo
- Se comienza extrayendo los datos de la API proporcionada y conviertiendo esta información en un dataframe
- Los datos vienen en formato JSON, por lo cual se aplica el método de normalización para ordenar los datos por columna
- Se realiza una inpección de los datos para cada columna buscando inconsistencias
- Se revisan todas las inconsistencias de los datos que puedan afectar en el tratamiento de estos (valores nulos, repetidos, en blanco)
- Se trabajan las inconsistencias, ya sea reeamplazando datos y/o borrando, según se estime conveniente para el análisis
- Se trasnforman los datos al tipo de datos que correspondan
- Se presenta resultado de dataframe
- Se grafican los resultados de cada item que puede influir en la renuncia de clientes
- Se entregan las Conclusiones
- Se entregan las recomendaciones 

Anexos
#### Diccionario de datos

- `customerID`: número de identificación único de cada cliente
- `Churn`: si el cliente dejó o no la empresa
- `gender`: género (masculino y femenino)
- `SeniorCitizen`: información sobre si un cliente tiene o no una edad igual o mayor a 65 años
- `Partner`: si el cliente tiene o no una pareja
- `Dependents`: si el cliente tiene o no dependientes
- `tenure`: meses de contrato del cliente
- `PhoneService`: suscripción al servicio telefónico
- `MultipleLines`: suscripción a más de una línea telefónica
- `InternetService`: suscripción a un proveedor de internet
- `OnlineSecurity`: suscripción adicional de seguridad en línea
- `OnlineBackup`: suscripción adicional de respaldo en línea
- `DeviceProtection`: suscripción adicional de protección del dispositivo
- `TechSupport`: suscripción adicional de soporte técnico, menor tiempo de espera
- `StreamingTV`: suscripción de televisión por cable
- `StreamingMovies`: suscripción de streaming de películas
- `Contract`: tipo de contrato
- `PaperlessBilling`: si el cliente prefiere recibir la factura en línea
- `PaymentMethod`: forma de pago
- `Charges.Monthly`: total de todos los servicios del cliente por mes
- `Charges.Total`: total gastado por el cliente