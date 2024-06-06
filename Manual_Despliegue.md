# 1. Implantación

## Fase 1. Seguridad de los datos en Amazon S3

### 1.1. Crear un bucket, aplicar una política de bucket y probar el acceso <br>
Primero será crear un bucket que se llame data-(id-bucket) en nuestro caso es este con las políticas determinadas y nada más <br>

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/ea6649ab-120b-441f-9329-b5f319588ea5)

Ahora crearemos un archivo en nuestro ordenador que se llame myfile.txt que tenga dentro “hola mundo” y lo cargamos dentro del bucket
![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/96ea883e-06a4-44ea-b716-49a75acf6c29)


A continuación crearemos una política para el bucket que acabamos de crear. Crearemos dos enunciados en la política:

El primer enunciado:

- Queremos permitir todas las acciones del servicio Amazon S3 para todas las entidades principales para los data-buckets y todos los objetos en él.


- Incluir la condición de que el ARN sea igual al ARN del rol de IAM voclabs, el usuario de IAM paulo o el usuario de IAM sofia.

En el segundo enunciado:

- Rechazar todas las acciones del servicio Amazon S3 para todas las entidades principales para los data-buckets y todos los objetos en él.

- Incluir la condición de que el ARN no sea igual al ARN del rol de IAM voclabs, el usuario de IAM paulo o el usuario de IAM sofia.

```JSON
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PermitirAccesoEspecifico",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:*",
            "Resource": [
                "arn:aws:s3:::data-bucket",
                "arn:aws:s3:::data-bucket/*"
            ],
            "Condition": {
                "ArnEquals": {
                    "aws:PrincipalArn": [
                        "arn:aws:iam::YOUR_ACCOUNT_ID:role/voclabs",
                        "arn:aws:iam::YOUR_ACCOUNT_ID:user/paulo",
                        "arn:aws:iam::YOUR_ACCOUNT_ID:user/sofia"
                    ]
                }
            }
        },
        {
            "Sid": "RechazarAccesoEspecifico",
            "Effect": "Deny",
            "Principal": "*",
            "Action": "s3:*",
            "Resource": [
                "arn:aws:s3:::data-bucket",
                "arn:aws:s3:::data-bucket/*"
            ],
            "Condition": {
                "StringNotEquals": {
                    "aws:PrincipalArn": [
                        "arn:aws:iam::YOUR_ACCOUNT_ID:role/voclabs",
                        "arn:aws:iam::YOUR_ACCOUNT_ID:user/paulo",
                        "arn:aws:iam::YOUR_ACCOUNT_ID:user/sofia"
                    ]
                }
            }
        }
    ]
} 
```


Verificaremos el acceso S3 en el inicio de sesión de paulo y mary. Uno de ellos tendrá acceso al bucket creado y el otro no.

Iniciaremos sesión como paulo en una ventana de incógnito del navegador. 

Una vez dentro comprobaremos que tiene acceso al bucket y que puede descargar objetos desde ahí.
![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/13e1878c-e01b-4f2f-b53e-8fb24e6f249f)

Si paulo intenta acceder a los otros buckets, no podrá ya que no posee permisos suficientes.
![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/25ab5d1b-3d44-4432-a213-3f362fc094e4)

A continuación haremos lo mismo con el usuario mary

Comprobamos que mary puede ver los buckets pero no puede acceder a ellos:
![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/0a7ab92a-3e45-4152-9c46-f7d3581b2385)

**¿Por qué el usuario Mary ve el error "Insufficient permissions to list objects"?**<br>
Mary ve el error "Insufficient permissions to list objects" porque la política de bucket aplicada deniega explícitamente el acceso a cualquier entidad que no sea el rol voclabs, el usuario Paulo o el usuario Sofía. La política tiene una condición Deny para cualquier entidad que no esté listada en NotPrincipal, y Mary no está incluida en la lista de entidades permitidas. Por lo tanto, su acceso es denegado.

**¿Puede explicar por qué los usuarios Mary y Paulo tienen distintos niveles de acceso a pesar de que se les han dado los mismos permisos S3 según la política IAM adjunta al grupo IAM Grupo de gerentes de cuenta, al cual ambos pertenecen?**<br>
Los usuarios Mary y Paulo tienen distintos niveles de acceso debido a la política de bucket específica que se aplica al data-bucket. Aunque ambos usuarios pertenecen al mismo grupo IAM y pueden tener políticas de IAM similares, la política del bucket prevalece en este caso. La política del bucket permite el acceso a Paulo específicamente (ya que su ARN está en la lista Principal), pero no a Mary. Por lo tanto, Mary no puede acceder al bucket, mientras que Paulo sí puede.



### 1.2. Habilitar el control de versiones y el registro de nivel de objetos en un bucket

Habilitaremos el control de versiones en el data-bucket. Para ello nos vamos a las propiedades de bucket y habilitamos el control de versiones para este bucket en concreto.
![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/a9fc7dcd-c7a3-4ae9-9775-442d49bc00b3)

Habilitaremos el registro de acceso al servidor en el data-bucket. 

Configuraremos los registros para que se escriban en el bucket s3-objects-access-log.
![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/eca62e6f-f217-4a9b-96d5-914887440c7d)

Verificaremos que la política del bucket para el bucket s3-objects-access-log ahora incluye un enunciado que permite que el servicio de registro Amazon S3 escribe objetos en el bucket

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/a4652c46-ec58-43e4-bf26-031b0329fe56)



### 1.3. Implementar la función de inventario S3 en un bucket

Habilitaremos la función de inventario S3 en data-bucket. Accedemos a la pestaña Administración del bucket y configuraremos la función
![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/9f10e6c1-9a8d-4fed-bb01-ba64fff0e687)
![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/508e77fe-fbc0-4b48-91fb-0f70269fae62)


### 1.4 Confirmar que el control de versiones funcione según lo planeado

Crearemos un archivo .csv de prueba para subirlo como el usuario paulo al data-bucket

Dentro de los detalles de nuestro archivo, en la pestaña Versiones podemos analizar las diferentes versoines del archivo en cuestión.

A continuación cambiaremos el archivo en local, agregandole algunos datos más y lo volveremos a subir con la misma cuenta.

Volveremos a comprobar en la pestaña de versiones que el archivo ahora posee una versión distinta. Si hacemos click en cada una de ella podremos ver los cambios realizados.

Ahora iniciaremos sesión con el usuario mary e intentaremos acceder a los objetos del data-bucket.

Estas dos últimas acciones generarán datos de registro en el access-log

### 1.5 Confirmar el registro a nivel de objeto y consultar los registros de acceso con Athena

Dentro del bucket acces-log veremos que se han generado objetos por cada acción realizada dentro del bucket. Para facilitar la lectura de estos objetos utilizaremos el servicio Amazon Athena.


Crearemos una tabla Athena desde los registros de acceso:

Creamos un bucket S3 llamado athena-results
Ejecutaremos una consulta desde la consola de Athena y configuraremos que la ubicación de los resultados sea el bucket recientemente creado
En la pestaña del Editor, ejecutaremos la siguiente consulta:

```sql 
CREATE EXTERNAL TABLE `default.bucket_logs`(
 `bucketowner` STRING,
 `bucket_name` STRING,
 `requestdatetime` STRING,
 `remoteip` STRING,
 `requester` STRING,
 `requestid` STRING,
 `operation` STRING,
 `key` STRING,
 `request_uri` STRING,
 `httpstatus` STRING,
 `errorcode` STRING,
 `bytessent` BIGINT,
 `objectsize` BIGINT,
 `totaltime` STRING,
 `turnaroundtime` STRING,
 `referrer` STRING,
 `useragent` STRING,
 `versionid` STRING,
 `hostid` STRING,
 `sigv` STRING,
 `ciphersuite` STRING,
 `authtype` STRING,
 `endpoint` STRING,
 `tlsversion` STRING,
 `accesspointarn` STRING,
 `aclrequired` STRING)
ROW FORMAT SERDE
 'org.apache.hadoop.hive.serde2.RegexSerDe'
WITH SERDEPROPERTIES (
 'input.regex'='([^ ]*) ([^ ]*) \\[(.*?)\\] ([^ ]*) ([^ ]*) ([^ ]*) ([^ ]*) ([^ ]*) (\"[^\"]*\"|-) (-|[0-9]*) ([^ ]*) ([^ ]*) ([^ ]*) ([^ ]*) ([^ ]*) ([^ ]*) (\"[^\"]*\"|-) ([^ ]*)(?: ([^ ]*) ([^ ]*) ([^ ]*) ([^ ]*) ([^ ]*) ([^ ]*) ([^ ]*) ([^ ]*))?.*$')
STORED AS INPUTFORMAT
 'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT
 'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
 's3://s3-objects-access-log-<UNIQUE-ID>/'
```

En la pestaña query results podremos ver la tabla bucket_logs  en la izquierda

Consultaremos la tabla para ver los detalles de acceso. 

Previsualizamos la tabla y ejecutamos la siguiente consulta 

```sql
SELECT requester, operation, key, httpstatus
FROM "default"."bucket_logs"
WHERE requester LIKE 'arn:aws:iam%';
```
**Resultado de la consulta:**

- La cláusula WHERE en esta consulta, filtra los resultados de manera que solo se incluyan los registros que estén relacionados a los usuarios IAM. Se registraron varias entradas para las acciones que se realizaron con elusuario paulo porque ese usuario puede acceder al bucket y a sus objetos. Esas acciones tienen un httpstatus de 200, ya que las solicitudes fueron exitosas. Las acciones realizadas por el usuario mary también aparecen. Sin embargo, aquellas acciones se muestran con un httpstatus de 403, ya que ella no tiene los permisos para acceder al bucket.

### 1.6 Revisar el informe de inventario S3 con S3 Select

En la consola de S3, en los detalles del data-bucket, seleccionamos la pestaña Administración. En Configuración de Inventario, seleccionamos Destino para configurar el Inventario.

Buscamos el archivo .parquet en el bucket de inventario y usaremos S3 Select para consultar el inventario y generar la consulta en formato JSON

## Fase 2: Protección de las VPC

### 2.1 Revisar VPC y los recursos asociados

En la consola de VPC comprobamos la configuración actual de la VPC. Veremos que tenemos una subred con una tabla de enrutamiento y una puerta de enlace de internet

En la consola de IAM buscamos el rol de VPCFlowLogsRole

En la consola de EC2 observamos los detalles de la instancia WebServer

Tiene asignada una dirección IPv4 pública.
Tiene adjunto un rol de IAM.
Tiene asociado un grupo de seguridad llamado Webserver Security Group.
La instancia se ejecuta en una subred llamada WebServer Subnet, la cual está en un LabVPC.


### 2.2 Crear un registro de flujo de la VPC


Creamos un registro de flujo de la VPC para LabVPC
 


### 2.3 acceder a la instancia WebServer en internet y revisar los registros de flujo de la VPC en CloudWatch


Accederemos a la dirección IP pública de la instancia del WebServer. Comprobaremos que no carga, ya que la configuración actual de los servicios del cliente no es la correcta.

Accederemosa la instancia de Cloud9 para probar el acceso a WebServer

Intentamos acceder a la instaciapor el puerto 80 mediante el comando:

```bash
nc -vz <WebServer-public-IP> 80
```

Después lo intentaremos por el puerto 22

```bash
nc -vz <WebServer-public-IP> 22
```

Estos intentos quedarán registrados en el grupo de registro LabVPCFlowLogs  en la consola de CloudWatch. En esta lista podremos comprobar las peticiones desde las diferentes IP y como estan siendo rechazadas.

### 2.4. Configurar la tabla de enrutamiento y los grupos de seguridad

Modificamos la tabla de enrutamiento que está asociada con la subred WebServerSubnet. Agregamos una segunda ruta a la tabla de enrutamiento de modo que el tráfico hacia y desde Internet (0.0.0.0/0) se enrute hacia la puerta de enlace de internet LabVPCIG existente.

Probaremos el acceso desde el puerto 80 a la instancia WebServer de nuevo. 
La conexión caduca o falla.


Modificaremos las reglas de entrada para el grupo de seguridad asociado con la instancia WebServer de manera que la página web de la instancia sea accesible desde Internet y que se permitan ciertas conexiones SSH hacia ella. Para ello, siga estos pasos:

 
Utilizaremos el comando nc para probar el acceso desde el puerto 22 a la instancia WebServer nuevamente.
La prueba debe ser correcta.
 
Utilizaremos el navegador para probar el acceso desde el puerto 80 a la página web en la instancia WebServer.
La prueba debe ser correcta. Se mostrará el mensaje “¡Hola mundo desde WebServer!”.
 
Nos conectamos a la instancia WebServer por la consola EC2
Después de conectarsejecutaremos un ping a amazon

### 2.5 Asegurar WebServerSubnet con una ACL de red
 En la consola de la VPC de Amazon, iremos a la página de detalles de la ACL de red asociada con WebServerSubnet en LabVPC.




Para probar si puede acceder al puerto 22 en la instancia WebServer, modificaremos la regla 100 de Allow (permitir) a Deny (denegar). Luego, ejecutaremos el comando nc.
La conexión falla o se agota el tiempo, lo que indica que ya no se permite el acceso. 


**Análisis**: las reglas de la ACL de red pueden bloquear el acceso de red incluso cuando las reglas de entrada del grupo de seguridad permiten el acceso. Los grupos de seguridad pueden bloquear el tráfico de red a nivel de instancia, sin embargo, las ACL de red pueden bloquear el tráfico a nivel de subred y, por lo tanto, ofrecen una capa adicional de seguridad.



Modificaremos la regla número 100 para permitir únicamente conexiones en el puerto 22. Luego, utilice netcat para confirmar si puede acceder al puerto 22.


La prueba debe ser correcta.



Editaremos las reglas de entrada para la ACL de re. Agregamos una regla nueva que permita el tráfico HTTP desde cualquier lugar.
Luego, confirmaremos si el tráfico HTTP está permitido intentando acceder a la página web en http://Direccion-publica-WebServer




 

### 2.6: Revisar NetworkFirewallVPC y los recursos asociados


Comprobaremos los recursos y configuraciones existentes de NetworkFirewallVPC.


       


Confirmamos el acceso a la instancia “WebServer2” en los puertos 80 y 22.


Verificaremos el acceso HTTP desde el navegador


Debería ver el mensaje “¡Hola mundo desde WebServer2!”.


Verificaremos el acceso SSH utilizando el comando nc en la terminal de AWS Cloud9.


El intento debe ser exitoso.


 
Iniciamos un sitio web adicional que se ejecute en el puerto 8080 de la instancia WebServer2 y pruebe el acceso.


Accederemos mediante la consola EC2 a la instancia WebServer2.


Después de conectar ejecutaremos el siguiente comando:

```BASH
python3 -m http.server 8080 &
```




En una pestaña de navegador aparte, cargaremos http://WebServer2-public-IP:8080 


Veremos que la conexión fue exitosa y aparecerá el mensaje “¡Hola mundo desde WebServer2 puerto 8080!”.
