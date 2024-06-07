

## Fase 1. Seguridad de los datos en Amazon S3

### 1.1. Crear un bucket, aplicar una política de bucket y probar el acceso <br>
Primero será crear un bucket que se llame data-(id-bucket) en nuestro caso es este con las políticas determinadas y nada más <br>

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/ea6649ab-120b-441f-9329-b5f319588ea5)

Ahora crearemos un archivo en nuestro ordenador que se llame myfile.txt que tenga dentro “hola mundo” y lo cargamos dentro del bucket
![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/96ea883e-06a4-44ea-b716-49a75acf6c29)


A continuación crearemos una política para el bucket que acabamos de crear. Crearemos dos enunciados en la política:

- El primer enunciado:

  - Queremos permitir todas las acciones del servicio Amazon S3 para todas las entidades principales para los data-buckets y todos los objetos en él.


  - Incluir la condición de que el ARN sea igual al ARN del rol de IAM voclabs, el usuario de IAM paulo o el usuario de IAM sofia.

- En el segundo enunciado:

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

- Iniciaremos sesión como paulo en una ventana de incógnito del navegador. 

- Una vez dentro comprobaremos que tiene acceso al bucket y que puede descargar objetos desde ahí.
![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/13e1878c-e01b-4f2f-b53e-8fb24e6f249f)

- Si paulo intenta acceder a los otros buckets, no podrá ya que no posee permisos suficientes.
![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/25ab5d1b-3d44-4432-a213-3f362fc094e4)

- A continuación haremos lo mismo con el usuario mary

- Comprobamos que mary puede ver los buckets pero no puede acceder a ellos:
![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/0a7ab92a-3e45-4152-9c46-f7d3581b2385)


**Análisis:** <br>
**¿Por qué el usuario Mary ve el error "Insufficient permissions to list objects"?**<br>
Mary ve el error "Insufficient permissions to list objects" porque la política de bucket aplicada deniega explícitamente el acceso a cualquier entidad que no sea el rol voclabs, el usuario Paulo o el usuario Sofía. La política tiene una condición Deny para cualquier entidad que no esté listada en NotPrincipal, y Mary no está incluida en la lista de entidades permitidas. Por lo tanto, su acceso es denegado.

**¿Por qué los usuarios Mary y Paulo tienen distintos niveles de acceso a pesar de que se les han dado los mismos permisos S3?**<br>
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
![1 4 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/ac3af9b4-7643-44b7-9973-27333f709547)

Dentro de los detalles de nuestro archivo, en la pestaña Versiones podemos analizar las diferentes versiones del archivo en cuestión.

A continuación cambiaremos el archivo en local, agregandole algunos datos más y lo volveremos a subir con la misma cuenta.

Volveremos a comprobar en la pestaña de versiones que el archivo ahora posee una versión distinta. Si hacemos click en cada una de ella podremos ver los cambios realizados.

Ahora iniciaremos sesión con el usuario mary e intentaremos acceder a los objetos del data-bucket.

Estas dos últimas acciones generarán datos de registro en el access-log

### 1.5 Confirmar el registro a nivel de objeto y consultar los registros de acceso con Athena

Dentro del bucket acces-log veremos que se han generado objetos por cada acción realizada dentro del bucket. Para facilitar la lectura de estos objetos utilizaremos el servicio Amazon Athena.


Crearemos una tabla Athena desde los registros de acceso:

- Creamos un bucket S3 llamado athena-results
  
- Ejecutaremos una consulta desde la consola de Athena y configuraremos que la ubicación de los resultados sea el bucket recientemente creado
- En la pestaña del Editor, ejecutaremos la siguiente consulta:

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

- Previsualizamos la tabla y ejecutamos la siguiente consulta 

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

- Tiene asignada una dirección IPv4 pública.
  
- Tiene adjunto un rol de IAM.
- Tiene asociado un grupo de seguridad llamado Webserver Security Group.
- La instancia se ejecuta en una subred llamada WebServer Subnet, la cual está en un LabVPC.


### 2.2 Crear un registro de flujo de la VPC


Creamos un registro de flujo de la VPC para LabVPC
 


### 2.3 acceder a la instancia WebServer en internet y revisar los registros de flujo de la VPC en CloudWatch


Accederemos a la dirección IP pública de la instancia del WebServer. Comprobaremos que no carga, ya que la configuración actual de los servicios del cliente no es la correcta.

Accederemos a la instancia de Cloud9 para probar el acceso a WebServer

- Intentamos acceder a la instaciapor el puerto 80 mediante el comando:

```bash
nc -vz <WebServer-public-IP> 80
```

- Después lo intentaremos por el puerto 22

```bash
nc -vz <WebServer-public-IP> 22
```

Estos intentos quedarán registrados en el grupo de registro LabVPCFlowLogs  en la consola de CloudWatch. En esta lista podremos comprobar las peticiones desde las diferentes IP y como estan siendo rechazadas.

En la consola de CloudWatch, podemos comprobar la transmisión del registro del grupo de registro LabVPCFlowLogs para verificar que los registros de acciones en los pasos anteriores se hayan registrado.


Filtramos las entradas de registro para mostrar solo los eventos que se originan desde la dirección IP pública en la instancia de AWS Cloud9 que antes se usó para ejecutar comandos en la tarea. 

**Análisis:** 
- La lista de eventos de registro se filtra para mostrar los escaneos de netcat que ejecutó en comparación con la instancia WebServer desde la terminal de AWS Cloud9. Cada entrada de registro muestra el número de puerto (por ejemplo, 80 o 22) en el que se realizó el intento.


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


**Análisis:** 
- Las reglas de la ACL de red pueden bloquear el acceso de red incluso cuando las reglas de entrada del grupo de seguridad permiten el acceso. Los grupos de seguridad pueden bloquear el tráfico de red a nivel de instancia, sin embargo, las ACL de red pueden bloquear el tráfico a nivel de subred y, por lo tanto, ofrecen una capa adicional de seguridad.



Modificaremos la regla número 100 para permitir únicamente conexiones en el puerto 22. Luego, utilice netcat para confirmar si puede acceder al puerto 22. La prueba debe ser correcta.



Editaremos las reglas de entrada para la ACL de red. Agregamos una regla nueva que permita el tráfico HTTP desde cualquier lugar.
Luego, confirmaremos si el tráfico HTTP está permitido intentando acceder a la página web en la dirección IP pública del web server




 

### 2.6: Revisar NetworkFirewallVPC y los recursos asociados


Comprobaremos los recursos y configuraciones existentes de NetworkFirewallVPC.


Confirmamos el acceso a la instancia “WebServer2” en los puertos 80 y 22.


- Verificaremos el acceso HTTP desde el navegador. Debería ver el mensaje “¡Hola mundo desde WebServer2!”.


- Verificaremos el acceso SSH utilizando el comando nc en la terminal de AWS Cloud9. El intento debe ser exitoso.


 
Iniciamos un sitio web adicional que se ejecute en el puerto 8080 de la instancia WebServer2 y pruebe el acceso.


- Accederemos mediante la consola EC2 a la instancia WebServer2.


- Después de conectar ejecutaremos el siguiente comando:

```BASH
python3 -m http.server 8080 &
```




- En una pestaña de navegador aparte, cargaremos la dirección IP del WebServer2 por el puerto 8080. Veremos que la conexión fue exitosa y aparecerá el mensaje “¡Hola mundo desde WebServer2 puerto 8080!”.

### 2.7 Crear un network firewall

En la consola de Amazon de la VPC, crearemos un firewall con el nombre NetworkFirewall y la siguiente configuarción:


### 2.8 Crear tablas de enrutamiento

Creamos una nueva tabla de enrutamiento con el nombre. 

Editamos la tabla de enrutamiento para agregar una nueva ruta.

 

Agregamos una asociación perimetral a IGW-Ingress-Route-Table para que la puerta de enlace de internet NetworkFirewallIG esté asociada con la tabla de enrutamiento.

 

Creamos otra tabla de enrutamiento en NetworkFirewallVPC para la subred FirewallSubnet.

 

Creamos otra tabla de enrutamiento en NetworkFirewallVPC para la Webserver2Subnet.

### 2.9: Configurar el registro del network firewall


Creamos un grupo de registros de CloudWatch  


En la configuración del NetworkFirewall que creó, vaya a la sección Detalles del firewall y configure tanto el registro de tipo Alerta como el registro de tipo Flujo. Establezca el destino del registro para ambos tipos de registro para utilizar el grupo de registros de CloudWatch NetworkFirewallVPCLogs. 

 

Cargamos el sitio web de la instancia WebServer2 en el puerto 80 en una nueva pestaña del navegador para probar la configuración de registro.

 

En la consola de CloudWatch, buscaremos eventos de registro en el grupo de registros NetworkFirewallVPCLogs. Buscaremos las entradas de registro que resultaron de la prueba que se realizó anteriormente.

**Análisis:** 
- Las entradas de registro de la búsqueda deberían mostrar la dirección IP pública como src_ip (para la entrada de registro de la solicitud de entrada) o dest_ip (para la entrada de registro de la respuesta de salida). La entrada de registro de la solicitud de entrada debería mostrar el intento de cargar el sitio web en dest_port del puerto 80, y la entrada de registro de la respuesta de salida debería mostrar src_port en el puerto 80.

 

### 2.10 Configurar la política del firewall y probar el acceso

Iremos a la página de detalles de NetworkFirewall y comenzaremos a crear el grupo de reglas.

Configuramos el grupo de reglas con estado con el nombre NetworkFirewallVPCRuleGroup y una capacidad de 100. 

 

A continuación, probamos las reglas del firewall

- En una nueva pestaña del navegador, cargamos la página web alojada en WebServer2 con la dirección IP pública. El intento debe funcionar porque la política del firewall ahora contiene una regla que permite el tráfico en el puerto TCP 80.

- Ahora en el IDE de AWS Cloud9, usaremos el comando netcat para probar el acceso SSH (puerto 22) a WebServer2. El intento debería funcionar correctamente.

- Nos conectaremos a WebServer2. El intento debería funcionar correctamente. Después de conectarse, ejecutaremos los siguientes comandos :
```bash
ping -c 3 www.amazon.com
sudo netstat -tulpn | grep -i listen
```

**Análisis:** 
- Los resultados del comando ping confirman que el acceso a Internet está funcionando y que se reciben respuestas a través del protocolo ICMP, que utiliza ping. Los resultados del comando netstat muestran qué puertos TCP tienen procesos en ejecución que están escuchando activamente en la instancia. Por ejemplo, el proceso sshd está escuchando en el puerto 22, y el proceso httpd está escuchando en el puerto 80. También debería ver que python3 todavía está escuchando en el puerto 8080.


En una nueva pestaña del navegador, cargamos la página web en la IP pública del WebServer2 por el puerto 8080. 

**Análisis:** 
- El intento debe fallar debido a la regla Denegar que creamos en la política del firewall de red. El servidor web sigue funcionando en el puerto 8080, el cual confirmamos con el comando netstat. Sin embargo, no puede acceder al servidor web en ese puerto debido a la regla de denegar en la política del firewall.

## Fase 3: Asegurar los recursos AWS con AWS KMS


### 3.1: Crear una clave administrada por el cliente y configurar la rotación de claves

Crearemos una clave administrada por el cliente de AWS KMS manteniendo la configuración predeterminada, excepto por los permisos Key administrator (Administrador de clave) y Key user (Usuario de clave) que se deben conceder al rol voclabs.


Ahora configuraremos la rotación de claves de AWS KMS en la nueva clave para que se realice automáticamente cada año.

 

### 3.2: Actualizar la política de claves de AWS KMS y analizar una política de IAM

Modificaremos la política de la clave MyKMSKey para que permita al usuario IAM sofia utilizar la clave.



**Análisis:**
- La política permite el control total de todos los buckets de S3 dentro de la cuenta y otorga la capacidad de cifrar y descifrar objetos. Esta política está adjunta al grupo de IAM FinancialAdvisorGroup, del cual el usuario sofia es miembro. 

 

###  3.3: Usar AWS KMS para cifrar datos en Amazon S3


Cambiaremos la configuración de cifrado en el bucket de S3 data-bucket para que el bucket utilice el cifrado SSE-KMS.

 
Crearemos un nuevo archivo .csv que usaremos para probar el cifrado. 
 
Ahora cargaremos este archivo desde la cuenta IAM sofia.

**Análisis:** 
- La carga se realizó correctamente porque sofia tiene permisos para cargar objetos, lo cual se le concedió a través de la política de bucket que rige sobre data-bucket. Ella también tiene permisos por una política de IAM para usar claves de AWS KMS. Finalmente, la clave de AWS KMS específica que utiliza el data-bucket para cifrar los datos almacenados en él tiene una política adjunta que permite que el usuario sofia use la clave. La combinación de estas tres configuraciones de seguridad le permite al usuario completar la acción.



Como sofia, intentaremos abrir o descargar el archivo .csv. Podemos hacerlo sin problema.

 

Ahora iniciaremos sesión como el usuario paulo e intentaremos abrir o descargar el objeto .csv. El intento debería fallar.

**Análisis:** 
- Esto demuestra cómo el cifrado de AWS KMS proporciona una capa adicional de seguridad más allá de la seguridad que ofrecen las políticas de bucket de S3 y las políticas de IAM. Sofia tiene permisos para abrir el archivo, pero Paulo no. Paulo sí tiene permiso para acceder al bucket y descargar otros objetos del bucket, otorgado en la política del bucket de S3 y en la política de IAM adjunta al grupo de IAM del cual es miembro. Sin embargo, la política de IAM no le otorga a Paulo el acceso al servicio AWS KMS que tiene Sofia. En el punto 3.2, agregamos a Sofía a la política de claves KMS utilizada por el data-bucket, pero no agregamos a Paulo. Debido a estas configuraciones de seguridad combinadas, Paulo no puede ver el archivo cifrado.  
 

### 3.4: Usar AWS KMS para cifrar el volumen raíz de una instancia de EC2

Ahora crearemos una nueva instancia de EC2 con la siguiente configuración:


- Amazon Linux 2 AMI como la AMI y t2.micro como el tipo de instancia.

- Importante: debe seleccionar “Amazon Linux 2” (no Amazon Linux 2023) como el tipo de AMI.

- Para el par de claves: seleccione vockey.

- Edite la configuración de red e impleméntela en la VPC NetworkFirewallVPC en la subred WebServerSubnet2. - Utilice el grupo de seguridad existente WebServer2SecurityGroup.

- En la configuración Configure storage (configuración de almacenamiento), seleccione la opción Advanced (Avanzado) y seleccione encrypt (cifrar) el volumen AMI root (raíz de AMI) con MyKMSKey.

- En Advanced details (Detalles avanzados), asigne WebServerInstanceProfile como el perfil de instancia IAM.

 

En la página de detalles de EncryptedInstance (Instancia de cifrado), seleccionamos la pestaña Storage (Almacenamiento) y verificamos que el volumen de raíz de la instancia esté cifrado.

### 3.5: Usar cifrado de sobre de AWS KMS para cifrar datos en su lugar

Nos conectamos a WebServer2 y crearemos un archivo para cifrar más tarde:

```bash
echo "Let's encrypt these file contents. Sensitive data here." > data_unencrypted.txt
cat data_unencrypted.txt
 ```

Utilizaremos la AWS CLI para generar una clave de datos a partir de la clave de AWS KMS:


- En la sesión de la instancia de EC2 Connect de WebServer2, ejecutaremos el siguiente comando para probar el acceso a AWS KMS:
```bash
aws kms list-keys
```

El comando devuelve una lista de claves de AWS KMS en la cuenta.

A continuación, ejecutaremos los siguientes comandos para generar una clave de datos para MyKMSKey, la guardaremos en una variable de bash y luego mostramos los detalles de la clave de datos en un formato JSON legible:

```bash
result=$(aws kms generate-data-key --key-id alias/MyKMSKey --key-spec AES_256)
echo $result | python3 -m json.tool
```

Ahora guardaremos la clave de datos en el disco:

- Para exportar el valor de CiphertextBlob del resultado y guardarlo en un archivo de texto en formato codificado en base64, ejecute los siguientes comandos:

```bash
dk_cipher=$(echo $result| jq '.CiphertextBlob' | cut -d '"' -f2)
echo $dk_cipher
echo $dk_cipher | base64 --decode > data_key_ciphertext
```

- Para verificar que la clave de datos se almacene en un formato cifrado (no legible por humanos), ejecute el siguiente comando:
```bash
cat data_key_ciphertext
```

- Volvemos a ejecutar el comando anterior, pero esta vez también guardando el resultado en un archivo en formato codificado en base64:
```bash
aws kms decrypt --ciphertext-blob fileb://./data_key_ciphertext --query Plaintext --output text | base64 --decode > data_key_plaintext_encrypted
 ```

Usaremos la clave de datos para cifrar el archivo que creó anteriormente.

Para cifrar el archivo de datos _unencrypted.txt que se creó en el paso anterior, ejecutamos el siguiente comando:
```bash
openssl enc -aes-256-cbc -salt -pbkdf2 -in data_unencrypted.txt -out data_encrypted -pass file:data_key_plaintext_encrypted
```
Para intentar leer el archivo, ejecutamos el siguiente comando:
```bash
cat data_encrypted
```

Ahora eliminaremos la version desencriptada del archivo con el comando:

```bash
rm data_unencrypted.txt
```
 

Descifraremos el archivo para demostrar que los datos son recuperables.

- Para descifrar datos y guardarlos en un nuevo archivo llamado data_decrypted, ejecutaremos el siguiente comando:
```bash
openssl enc -d -aes-256-cbc -pbkdf2 -in data_encrypted -out data_decrypted.txt -pass file:./data_key_plaintext_encrypted
```

Para imprimir los resultados y garantizar que los datos son ahora legibles, ejecutaremos el siguiente comando:
```bash
cat data_decrypted.txt
```
Veremos el texto del archivo original data_unencrypted.txt.


### 3.6: usar AWS KMS para cifrar datos confidenciales en Secrets Manager


En la consola de Secrets Manager, creamos un nuevo secreto de tipo Other type of secret (Otro tipo de secreto).

- Asignamos una clave de secret con el valormy secret data

- Lo cifraremos con su clave MyKMSKey y nombre del secreto mysecret.


Nos conectaremos a la instancia WebServer2 y luego utilizaremos la consola para recuperar el secreto.

