# Proxy_inverso

## La salida del comando nginx -t en ambos contenedores (rundash-proxy y rundash-web).
![CAP1](https://github.com/Ismail-wq2/Proxy_inverso/blob/main/Practica2_InversoProxy/Imagen%20pegada%20(5).png)
![CAP2](https://github.com/Ismail-wq2/Proxy_inverso/blob/main/Practica2_InversoProxy/Imagen%20pegada%20(8).png)
## La comprobación de puertos expuestos (docker port rundash-web vs docker port rundash-proxy) y el intento fallido de conexión directa a la IP interna del backend desde el anfitrión.
![CAP3](https://github.com/Ismail-wq2/Proxy_inverso/blob/main/Practica2_InversoProxy/Imagen%20pegada%20(12).png)
![CAP4](https://github.com/Ismail-wq2/Proxy_inverso/blob/main/Practica2_InversoProxy/Imagen%20pegada%20(13).png)
## El funcionamiento en el navegador abriendo http://planes.daw y http://puertos.daw a través del proxy.
![CAP5](https://github.com/Ismail-wq2/Proxy_inverso/blob/main/Practica2_InversoProxy/Imagen%20pegada%20(9).png)
![CAP6](https://github.com/Ismail-wq2/Proxy_inverso/blob/main/Practica2_InversoProxy/Imagen%20pegada%20(10).png)
![CAP7](https://github.com/Ismail-wq2/Proxy_inverso/blob/main/Practica2_InversoProxy/Imagen%20pegada%20(11).png)
## Una captura en paralelo con la ejecución de tail -f /var/log/nginx/access.log en proxy y backend, destacando la diferencia de la IP de origen registrada en cada uno.
![CAP8](https://github.com/Ismail-wq2/Proxy_inverso/blob/main/Practica2_InversoProxy/Imagen%20pegada%20(14).png)
