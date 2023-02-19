Laboratorio redes y Servicios IPv4:
 #
`A) Metodología`: El desarrollo del laboratorio se realizó de izquierda a derecha, iniciando por la configuración de la Intranet BOG. Se realizó la topología con sus respectivos cableados, anotando todos los puertos e interfaces requeridas. Se conectaron todos los componentes con sus respectivos cables y, una vez realizado el cableado, se efectuó la tabla de subneteo requerida para la configuración de cada VLAN. 

![Subneteo BOG](https://user-images.githubusercontent.com/125773121/219905981-ac3d2359-3be6-46e9-bd34-d7706508b48e.jpg)
![Subneteo MAD](https://user-images.githubusercontent.com/125773121/219906009-b2187c44-d81f-486e-9f8a-206e21f5dcd1.jpg)

Lo primero fue configurar el router 1 de la Intranet BOG, en el router se configuraron todas las VLANs (Ing, Tech y Native), los procesos de encapsulación y de enrutamiento. Luego se configuraron todas las VLANs y el servidor DHCP para la intranet BOG. Una vez el servidor DHCP estuvo preparado, se configuró el servidor DNS y el Servidor Web, cuando la configuración fue correcta se estructuró el Switch DMZ utilizando el protocolo de traducción NAT para lograr conectividad con el router , luego se utilizó el mismo protocolo de traducción en el router 1 BOG para lograr la comunicación entre la intranet y el switch DMZ.

Posteriormente, se procedió a realizar la configuración de la red de Internet, la cual posee 4 routers. A estos se le añadieron los módulos correspondientes para lograr utilizar conexión con cables seriales. Después, se utilizó el protocolo de enrutamiento EIGRP que, una vez se verificó su funcionamiento, se realizó la configuración de la Intranet MAD, luego se inicializaron todas las VLANS, se les asignaron direcciones IP, se configuraron los links de truncamiento y luego su conectividad fue verificada. Una vez se corroboró la comunicación entre todas las redes, se procedió a realizar las restricciones de puerto solicitadas. Tras verificarse que todas las restricciones fueron aplicadas correctamente, se procede a realizar la documentación de la configuración de todos los routers y switches que fueron empleados en la topología. 
# 
`B) Resultados de Configuración y Verificación`

`Asignación`
- Se utilizó asignación dinámica en toda la topología de red. Las únicas asignaciones dinámicas fueron para el servidor web y DNS, que requieren IP's estáticas ya que son las únicas que no pueden cambiar debido a su naturaleza.
#
`Traducción`

- La producción de direcciones se realizó interfaces, las interfaces de salida fueron asignadas con NAT Outside y las de entrada, NAT Inside.
#
`ACLs`
- Las Access List fueron configuradas en los routers de salida de las redes de Intranet, siendo R1_BOG y R2_ESP, ya que son los que controlan el tráfico hacia las subredes. Este fue el servicio de IPv4 implementado.
#
`Protocolos de Enrutamiento`
- Se utilizó el protocolo EIGRP en todas las interfaces de los routers de Internet. Todas las conexiones de los ISP necesitaron ser configuradas mediante este protocolo. Las interfaces que se requirieron ser configuradas son aquellas que se conectan  entre los routers.
#
`Evidencia de Direccionamiento`

![Direccionamiento](https://user-images.githubusercontent.com/125773121/219917009-5949e1a2-37e8-4b6f-a0fc-92f5fbd4e19b.jpg)

`Conclusiones`
- Es importante realizar un correcto proceso de subneteo y direccionamiento IP para evitar contratiempos a la hora de enviar paquetes entre las redes. Es esencial conocer los procesos de traducción de IP's para que el flujo de datos sea eficiente y garantizar requerimientos del cliente, que solicitó restricciones en la red para que no todos los usuarios pudiesen tener acceso a la misma información. Cabe resaltar que pueden presentarse dificultades al conectar diferentes VLANs a WAN y podemos concluir que EIGRP resultó ser el el mejor protocolo de direccionamiento para el correcto manejo de esta red empresarial. Un reto importante fue configurar correctamente las ACLs para restringir el acceso de los usuarios del área de Vicepresidencia en la Intranet Madrid, que deben tener restringido el acceso al servidor Web por HTTPs y HTTP.


