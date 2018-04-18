# Pasos Instalador
- Paso 'A':
    En este paso se configuran los datos de conexión con wubook. Si estas haciendo una instalación local deberás desmarcar el 'check' que habilita las 'notificaciones push'.
    Cuando finaliza el paso de forma correcta se traen las habitaciones y planes que ya estuviesen creados en wubook.
- Paso 'B':
    Es este paso se configuran los modelos 'parity'. En caso de no existir ninguno se podrán crear desde el propio instalador. Se tiene que tener en cuenta que este instalador NO le dice a wubook que tarifa/restricción usar como parity en su sistema, esto se tiene que hacer manualmente desde la cuenta de wubook.
    También puedes marcas el 'check' para importar datos desde wubook en unas determinadas fechas.

*** En todos los escenarios el 'Paso A' es obligatorio.

## Tengo una instancia nueva (limpia) de Odoo
Este caso es el más sencillo, simplemente sigue los pasos del instalador.

## Tengo una instancia de Odoo con datos (tarifas, restricciones, disponibilidad)
En este caso deberás sacrificar una de las dos fuentes (Odoo o Wubook). Si sacrificas Odoo, sería como una instalación limpia... si sacrificas Wubook:
- Verifica que no tienes ningún plan creado en wubook (tarifas, restricciones, ..)
- Verifica que no tienes ninguna habitación creada en wubook

En definitiva, limpia tu cuenta de wubook. Una vez limpia inicia la instalación del módulo y omite el 'Paso B'. Dirígete a la configuración de Wubook y usa el botón "resync".
El botón "resync" creará los planes que tengas en Odoo en Wubook y asignará el nuevo id generado, marcara para subir todos los valores de los planes y disponibilidad con fecha a futuro, rehabilitará las notificaciones push, subirá las habitaciones virtuales y les asignará el nuevo id de Wubook además de una nueva secuencia, **prondrá todas las reservas como "normales" (las reservas quedarán 'desenganchadas' de Wubook)**, trae de nuevo la información de los 'channels' y reinicia las incidencias (las marca como leídas).

Como se omitió el 'Paso B', se tiene que configurar manualmente el modulo en la pantalla correspondiente.

_Es importante tener en cuenta que la opción de 'resync' está pensada para configurar cuentas nuevas de Wubook con datos de Odoo una única vez. Tal y como funciona el instalador en el 'Paso A', si la cuenta de Wubook no estuviese limpia se duplicarían datos en Wubook y Odoo..._