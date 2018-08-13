# Adultos, niños y bebés
No se hace checkin hasta los 16 años. Pero evidentemente un niño de 15 años necesita una cama. 

Si la reserva es de 2 Adultos + 2 bebés, los recepcionistas se buscan la vida para ver como se alojan en una doble a toda la familia, por ejemplo: Puede que uno este en Cuna y el otro duerma con los padres... Puede que pidan dos cunas... La dispo serian 2

Si piden una cama supletoria para el niño de 15 años... La dispo serian 2+1 (2 checkin). Y puede que los recepcionistas los pasen a una triple por ejemplo...
No podemos perder el numero de adultos/niños porque es informacion crucial para el recepcionista.

Q. ¿El criterio seria contar que los niños tienen más de 16 años y luego ya el recepcionista ve si son menores?
¿Al revés... si el cliente selecciona doble +1 niño siempre entender que le pillan la doble porque el niño necesita cuna y no cama... ? :boom: 

Booking te deja reservar una Habitación Doble Superior - 1 o 2 camas, aunque indiques que se van a alojar 2 Adultos + 1 Niño ... Aunque le indiques que el niño tiene 17 años :open_mouth: En el listado de hab. disponibles, te ofrece una triple y dos dobles... Da a entender que el niño no es un bebé y ocupa capacidad.

![Reserva de Booking](https://image.ibb.co/htj339/086e9eef_369a_4094_93fa_07efa1fea1fe.jpg)
Una reserva para 2 adultos + 1 niño y Booking ha dejado elegir una doble estándard... En WuBook ha entrado la reserva para 2 adultos en el tipo de hab. correcto.

El problema con Odoo es ese, se esta leyendo el campo "guest" y viene a 2... pero bueno.. ya hemos dado con un solución y va a ser poner los niños sin que estos cuenten como ocupantes. Como está haciendo Booking vamos.

En Hootel si ponen la habitación con capacidad para 2 personas, e intentan meter a un bebe en la casilla de niños, tal y como esta ahora no les permitiría porque son tres plazas y eso sería supletoria o triple.

## Resumen
* Cuando el niño ya no usa cuna entonces cuenta una plaza :sleeping_bed:  
* Si es bebé y duerme con sus padres o usa cuna entonces no cuenta plaza :baby_bottle: 

## Conclusión 
Si añades un niño necesitas una cama supletoria o moverte a una habitación de mayor capacidad.
Si es un bebé no se añade como niño, por lo tanto _necesitamos una forma de indicar que hay un bebé_, que bien duerme con los padres en la misma cama o duerme en una cuna.


