===============================
       README - PRUEBA DE CARGA
===============================

1. Descripción
--------------
Este proyecto realiza una prueba de carga sobre el endpoint de login 
https://fakestoreapi.com/auth/login usando Apache JMeter. 

Los usuarios se parametrizan desde un archivo CSV para simular múltiples 
usuarios concurrentes.

2. Tecnologías utilizadas
-------------------------
- Apache JMeter versión 5.6.3 (o la que estés usando)
- Java JDK 17+
- Windows 11


3. Estructura del proyecto
--------------------------
jmeter-login-test/
├── login_test.jmx         (script de prueba de JMeter)
├── data/
│   └── users.csv          (usuarios parametrizados)
├── README.txt             (este archivo)
└── conclusiones.txt       (hallazgos y conclusiones de la prueba)

4. Instrucciones para ejecutar
------------------------------
1) Clonar o descargar el repo:
   git clone https://github.com/gabojobrs/jmeter-login-test.git

2) Abrir JMeter:
   - Ir al directorio de instalación de JMeter
   - Ejecutar: bin/jmeter.bat

3) Abrir el plan de pruebas login_test.jmx

4) Verificar que el CSV Data Set Config tenga la ruta correcta al archivo:
   data/users.csv

5) Ejecutar el test presionando "Start" (▶️)

6) Consultar resultados en los listeners:
   - Summary Report
   - View Results Tree

5. Escenario de prueba
-----------------------
- Objetivo: Probar carga concurrente en endpoint de login
- TPS objetivo: 20 transacciones por segundo
- Tiempo máximo de respuesta: 1.5 segundos
- Error aceptable: menor al 3%
- Usuarios simulados: 20+
- Datos CSV:

  username,password
  donero,ewedon
  kevinryan,kev02937@
  johnd,m38rmF$
  derek,jklg*_56
  mor_2314,83r5^_

6. Notas importantes
---------------------
- Algunos usuarios pueden no tener credenciales válidas, lo cual genera 
  errores esperados (401, 403).
- Estos errores se consideran en la tasa de error permitida.
- Se valida que las respuestas tengan código 201 con Response Assertion.

7. Autor
---------
Gabriel Borrero
https://github.com/gabojobrs

--------------------------------