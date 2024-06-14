**Índice**

[Fase 1: Aseguramiento de datos en Amazon S3](#fase-1-seguridad-de-los-datos-en-amazon-s3)
- [Tarea 1.1: Crear un bucket, aplicar una política de bucket y probar el acceso](#11-crear-un-bucket-aplicar-una-política-de-bucket-y-probar-el-acceso)
- [Tarea 1.2: Habilitar el control de versiones y el registro de nivel de objetos en un bucket](#12-habilitar-el-control-de-versiones-y-el-registro-de-nivel-de-objetos-en-un-bucket)
- [Tarea 1.3: Implementar la función de inventario S3 en un bucket](#13-implementar-la-función-de-inventario-s3-en-un-bucket)
- [Tarea 1.4: Confirmar que el control de versiones funciona según lo planeado](#14-confirmar-que-el-control-de-versiones-funcione-según-lo-planeado)
- [Tarea 1.5: Confirmar el registro a nivel de objeto y consultar los registros de acceso con Athena](#15-confirmar-el-registro-a-nivel-de-objeto-y-consultar-los-registros-de-acceso-con-athena)
- [Tarea 1.6: Revisar el informe de inventario S3 con S3 Select](#16-revisar-el-informe-de-inventario-s3-con-s3-select)

[Fase 2: Aseguramiento de las VPC](#fase-2-aseguramiento-de-las-vpc)
- [Tarea 2.1: Revisar LabVPC y los recursos asociados](#21-revisar-vpc-y-los-recursos-asociados)
- [Tarea 2.2: Crear un registro de flujo de VPC](#22-crear-un-registro-de-flujo-de-la-vpc)
- [Tarea 2.3: Scceder a la instancia WebServer en internet y revisar los registros de flujo VPC en CloudWatch](#23-acceder-a-la-instancia-webserver-en-internet-y-revisar-los-registros-de-flujo-de-la-vpc-en-cloudwatch)
- [Tarea 2.4: Configurar la tabla de enrutamiento y la configuración del grupo de seguridad](#24-configurar-la-tabla-de-enrutamiento-y-los-grupos-de-seguridad)
- [Tarea 2.5: Asegurar la WebServerSubnet con una ACL de red](#25-asegurar-webserversubnet-con-una-acl-de-red)
- [Tarea 2.6: Revisar NetworkFirewallVPC y los recursos asociados](#26-revisar-networkfirewallvpc-y-los-recursos-asociados)
- [Tarea 2.7: Crear un network firewall](#27-crear-un-network-firewall)
- [Tarea 2.8: Crear tablas de enrutamiento](#28-crear-tablas-de-enrutamiento)
- [Tarea 2.9: Configurar el registro del network firewall](#29-configurar-el-registro-del-network-firewall)
- [Tarea 2.10: Configurar la política del firewall y probar el acceso](#210-configurar-la-política-del-firewall-y-probar-el-acceso)
  
[Fase 3: Asegurar los recursos AWS con AWS KMS](#fase-3-asegurar-los-recursos-aws-con-aws-kms)
- [Tarea 3.1: Crear una clave administrada por el cliente y configurar la rotación de claves](#31-crear-una-clave-administrada-por-el-cliente-y-configurar-la-rotación-de-claves)
- [Tarea 3.2: Actualizar la política de claves de AWS KMS y analizar una política de IAM](#32-actualizar-la-política-de-claves-de-aws-kms-y-analizar-una-política-de-iam)
- [Tarea 3.3: Usar AWS KMS para cifrar datos en Amazon S3](#33-usar-aws-kms-para-cifrar-datos-en-amazon-s3)
- [Tarea 3.4: Usar AWS KMS para cifrar el volumen de raíz de una instancia de EC2](#34-usar-aws-kms-para-cifrar-el-volumen-raíz-de-una-instancia-de-ec2)
- [Tarea 3.5: Usar cifrado de sobre de AWS KMS para cifrar datos en su lugar](#35-usar-cifrado-de-sobre-de-aws-kms-para-cifrar-datos-en-su-lugar)
- [Tarea 3.6: Usar AWS KMS para cifrar datos confidenciales en Secrets Manager](#36-usar-aws-kms-para-cifrar-datos-confidenciales-en-secrets-manager)
  
[Fase 4: Supervisión y registro](#fase-4-supervisión-y-registro)
- [Tarea 4.1: Usar CloudTrail para registrar las llamadas a la API de Amazon S3](#41-usar-cloudtrail-para-registrar-las-llamadas-a-la-api-de-amazon-s3)
- [Tarea 4.2: Usar registros CloudWatch para supervisar registros seguros](#tarea-42-usar-registros-cloudwatch-para-supervisar-registros-seguros)
- [Tarea 4.3: Crear una alarma de CloudWatch para enviar notificaciones sobre incidentes de seguridad](#43-crear-una-alarma-de-cloudwatch-para-enviar-notificaciones-de-incidentes-de-seguridad)
- [Tarea 4.4: Configurar AWS Config para evaluar la configuración de seguridad y corregir la configuración de los recursos AWS](#44-configurar-aws-config-para-evaluar-la-configuración-de-seguridad-y-corregir-la-configuración-de-los-recursos-aws)

## Fase 1. Seguridad de los datos en Amazon S3

### 1.1. Crear un bucket, aplicar una política de bucket y probar el acceso <br>
Primero será crear un bucket que se llame `data-bucket-<unique-ID>` en nuestro caso es este con las políticas determinadas y nada más <br>

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/ea6649ab-120b-441f-9329-b5f319588ea5)

Ahora crearemos un archivo en nuestro ordenador que se llame myfile.txt que tenga dentro “hola mundo” y lo cargamos dentro del bucket
![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/96ea883e-06a4-44ea-b716-49a75acf6c29)


A continuación crearemos una política para el bucket que acabamos de crear. Crearemos dos enunciados en la política:

- El primer enunciado:

  - Queremos permitir todas las acciones del servicio Amazon S3 para todas las entidades principales para los data-buckets y todos los objetos en él.


  - Incluir la condición de que el ARN sea igual al ARN del rol de IAM voclabs, el usuario de IAM *paulo* o el usuario de IAM *sofia*.

- En el segundo enunciado:

  - Rechazar todas las acciones del servicio Amazon S3 para todas las entidades principales para los data-buckets y todos los objetos en él.

  - Incluir la condición de que el ARN no sea igual al ARN del rol de IAM voclabs, el usuario de IAM *paulo* o el usuario de IAM *sofia*.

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


Verificaremos el acceso S3 en el inicio de sesión de *paulo* y *mary*. Uno de ellos tendrá acceso al bucket creado y el otro no.

- Iniciaremos sesión como *paulo* en una ventana de incógnito del navegador. 

- Una vez dentro comprobaremos que tiene acceso al bucket y que puede descargar objetos desde ahí.
![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/13e1878c-e01b-4f2f-b53e-8fb24e6f249f)

- Si *paulo* intenta acceder a los otros buckets, no podrá ya que no posee permisos suficientes.
![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/25ab5d1b-3d44-4432-a213-3f362fc094e4)

- A continuación haremos lo mismo con el usuario *mary*

- Comprobamos que *mary* puede ver los buckets pero no puede acceder a ellos:
![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/0a7ab92a-3e45-4152-9c46-f7d3581b2385)


**Análisis:** <br>
**¿Por qué el usuario Mary ve el error "Insufficient permissions to list objects"?**<br>
Mary ve el error "Insufficient permissions to list objects" porque la política de bucket aplicada deniega explícitamente el acceso a cualquier entidad que no sea el rol voclabs, el usuario Paulo o el usuario Sofía. La política tiene una condición Deny para cualquier entidad que no esté listada en NotPrincipal, y Mary no está incluida en la lista de entidades permitidas. Por lo tanto, su acceso es denegado.

**¿Por qué los usuarios Mary y Paulo tienen distintos niveles de acceso a pesar de que se les han dado los mismos permisos S3?**<br>
Los usuarios Mary y Paulo tienen distintos niveles de acceso debido a la política de bucket específica que se aplica al *data-bucket*. Aunque ambos usuarios pertenecen al mismo grupo IAM y pueden tener políticas de IAM similares, la política del bucket prevalece en este caso. La política del bucket permite el acceso a Paulo específicamente (ya que su ARN está en la lista Principal), pero no a Mary. Por lo tanto, Mary no puede acceder al bucket, mientras que Paulo sí puede.



### 1.2. Habilitar el control de versiones y el registro de nivel de objetos en un bucket

Habilitaremos el control de versiones en el *data-bucket*. Para ello nos vamos a las propiedades de bucket y habilitamos el control de versiones para este bucket en concreto.
![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/a9fc7dcd-c7a3-4ae9-9775-442d49bc00b3)

Habilitaremos el registro de acceso al servidor en el *data-bucket*. 

Configuraremos los registros para que se escriban en el bucket s3-objects-access-log.
![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/eca62e6f-f217-4a9b-96d5-914887440c7d)

Verificaremos que la política del bucket para el bucket s3-objects-access-log ahora incluye un enunciado que permite que el servicio de registro Amazon S3 escribe objetos en el bucket

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/a4652c46-ec58-43e4-bf26-031b0329fe56)



### 1.3. Implementar la función de inventario S3 en un bucket

Habilitaremos la función de inventario S3 en *data-bucket*. Accedemos a la pestaña **Administración** del bucket y configuraremos la función
![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/9f10e6c1-9a8d-4fed-bb01-ba64fff0e687)
![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/508e77fe-fbc0-4b48-91fb-0f70269fae62)


### 1.4 Confirmar que el control de versiones funcione según lo planeado

Crearemos un archivo ``.csv`` de prueba para subirlo como el usuario *paulo* al *data-bucket*
![1 4 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/ac3af9b4-7643-44b7-9973-27333f709547)
![1 4 2](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/90d0cf6c-d8e0-43b2-bab9-6fe6df4d6675)


Dentro de los detalles de nuestro archivo, en la pestaña Versiones podemos analizar las diferentes versiones del archivo en cuestión.
![1 4 4](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/5920f001-1442-403d-b19e-0e6afaad0dad)

A continuación cambiaremos el archivo en local, agregandole algunos datos más y lo volveremos a subir con la misma cuenta.

Volveremos a comprobar en la pestaña de **Versiones** que el archivo ahora posee una versión distinta. Si hacemos click en cada una de ella podremos ver los cambios realizados.
![1 4 5](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/ef41959a-faf9-4534-963b-e83dfb0089ae)

Al darle a abrir a la version se nos descargar el archivo y como podemos observar una vez lo abrimos vemos que se nos quedo registrado el nuevo codigo que añadimos anteriormente.
![1 4 6](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/8a94558d-5f06-48d0-88ee-9414afc4c56c)


Ahora iniciaremos sesión con el usuario *mary* e intentaremos acceder a los objetos del *data-bucket*.
![1 4 7](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/efdd6b96-b7e2-407d-9221-5df87249065e)

Estas dos últimas acciones generarán datos de registro en el *access-log*

### 1.5 Confirmar el registro a nivel de objeto y consultar los registros de acceso con Athena

Dentro del bucket *acces-log* veremos que se han generado objetos por cada acción realizada dentro del bucket. Para facilitar la lectura de estos objetos utilizaremos el servicio Amazon Athena.


Crearemos una tabla Athena desde los registros de acceso:

- Creamos un bucket S3 llamado ``athena-results``
  
- Ejecutaremos una consulta desde la consola de Athena y configuraremos que la ubicación de los resultados sea el bucket recientemente creado
![1 5 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/fa697c2d-2b23-4cc5-b7d7-82e12d08853e)

- En la pestaña del **Editor**, ejecutaremos la siguiente consulta:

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

En la pestaña query results podremos ver la tabla **bucket_logs**  en la izquierda
![1 5 2](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/c1904361-fe52-40f9-a184-d2ea39c96b29)


Consultaremos la tabla para ver los detalles de acceso. 

- Previsualizamos la tabla y ejecutamos la siguiente consulta 

```sql
SELECT requester, operation, key, httpstatus
FROM "default"."bucket_logs"
WHERE requester LIKE 'arn:aws:iam%';
```
**Resultado de la consulta:**
Y vemos que se ha quedado el registro de acceso con un determinado usuario
![1 5 3](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/b5cca42a-4ce0-4687-b6a3-d415d9673fc0)

- La cláusula WHERE en esta consulta, filtra los resultados de manera que solo se incluyan los registros que estén relacionados a los usuarios IAM. Se registraron varias entradas para las acciones que se realizaron con elusuario *paulo* porque ese usuario puede acceder al bucket y a sus objetos. Esas acciones tienen un httpstatus de 200, ya que las solicitudes fueron exitosas. Las acciones realizadas por el usuario *mary* también aparecen. Sin embargo, aquellas acciones se muestran con un httpstatus de 403, ya que ella no tiene los permisos para acceder al bucket.
![1 5 4](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/7f9ffa09-082f-4b4b-9c0f-7673a98c5ea7)


### 1.6 Revisar el informe de inventario S3 con S3 Select

En la consola de S3, en los detalles del *data-bucket*, seleccionamos la pestaña **Administración**. En **Configuración de Inventario**, seleccionamos **Destino** para configurar el **Inventario.**
![1 6 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/c5a0dd57-1882-4d1e-9100-3ad28b6817c6)


Buscamos el archivo ``.parquet`` en el bucket de inventario y usaremos S3 Select para consultar el inventario y generar la consulta en formato JSON
![1 6 2](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/f236cc8a-cad8-4bb2-87d5-b5fe79c73abf)


## Fase 2: Aseguramiento de las VPC

### 2.1 Revisar VPC y los recursos asociados

En la consola de VPC comprobamos la configuración actual de la VPC. Veremos que tenemos una subred con una tabla de enrutamiento y una puerta de enlace de internet
![2 1 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/9b595fbf-0cec-455f-9e72-f02e8e967172)


En la consola de IAM buscamos el rol de *VPCFlowLogsRole*
![2 1 2](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/383e256a-39da-48ac-965c-939722ed3f2c)

En la consola de EC2 observamos los detalles de la instancia *WebServer*

- Tiene asignada una dirección IPv4 pública.
  
- Tiene adjunto un rol de IAM.
- Tiene asociado un grupo de seguridad llamado *WebServer Security Group*.
- La instancia se ejecuta en una subred llamada *WebServer Subnet*, la cual está en un *LabVPC*.
![2 1 3](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/e56066fb-0e15-40b7-93ad-d59437a3d610)



### 2.2 Crear un registro de flujo de la VPC


Creamos un registro de flujo de la VPC para *LabVPC* y le asignaremos el rol del apartado anterior *VPCFlowLogsRole*

![2 2 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/900e9e9e-c8be-4695-a6f0-07d87b5b9857)



### 2.3 acceder a la instancia WebServer en internet y revisar los registros de flujo de la VPC en CloudWatch


Accederemos a la dirección IP pública de la instancia del WebServer. Comprobaremos que no carga, ya que la configuración actual de los servicios del cliente no es la correcta.

Accederemos a la instancia de Cloud9 para probar el acceso a *WebServer*

- Intentamos acceder a la instaciapor el puerto 80 mediante el comando:

```bash
nc -vz <WebServer-public-IP> 80
```

- Después lo intentaremos por el puerto 22

```bash
nc -vz <WebServer-public-IP> 22
```

Estos intentos quedarán registrados en el grupo de registro *LabVPCFlowLogs*  en la consola de CloudWatch. En esta lista podremos comprobar las peticiones desde las diferentes IP y como estan siendo rechazadas.

En la consola de CloudWatch, podemos comprobar la transmisión del registro del grupo de registro *LabVPCFlowLogs* para verificar que los registros de acciones en los pasos anteriores se hayan registrado.


Filtramos las entradas de registro para mostrar solo los eventos que se originan desde la dirección IP pública en la instancia de AWS Cloud9 que antes se usó para ejecutar comandos en la tarea.
![2 3 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/0c44f333-65d3-4369-9554-af899fa98d4f)


**Análisis:** <br>
  La lista de eventos de registro se filtra para mostrar los escaneos de netcat que ejecutó en comparación con la instancia *WebServer* desde la terminal de AWS Cloud9. Cada entrada de registro muestra el número de puerto (por ejemplo, 80 o 22) en el que se realizó el intento.


### 2.4. Configurar la tabla de enrutamiento y los grupos de seguridad

Modificamos la tabla de enrutamiento que está asociada con la subred *WebServerSubnet*. Agregamos una segunda ruta a la tabla de enrutamiento de modo que el tráfico hacia y desde Internet (0.0.0.0/0) se enrute hacia la puerta de enlace de internet *LabVPCIG* existente.
![2 4 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/ba80dce5-4f6b-4ec9-adc1-22ac0afe7be4)

Probaremos el acceso desde el puerto 80 a la instancia *WebServer* de nuevo. 
La conexión caduca o falla.


Modificaremos las reglas de entrada para el grupo de seguridad asociado con la instancia  *WebServer* de manera que la página web de la instancia sea accesible desde Internet y que se permitan ciertas conexiones SSH hacia ella. Para ello, siga estos pasos:
![2 4 2](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/60e4d605-88be-44dd-a00b-edbfae482a21)

 
Utilizaremos el comando nc para probar el acceso desde el puerto 22 a la instancia  *WebServer* nuevamente.
La prueba debe ser correcta.

![2 4 3](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/7689ad30-9032-49ee-9031-d2f3d34ebe11)

 
Utilizaremos el navegador para probar el acceso desde el puerto 80 a la página web en la instancia WebServer.
La prueba debe ser correcta. Se mostrará el mensaje “¡Hola mundo desde WebServer!”.

![2 4 4](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/869b1f70-27ce-4f97-b20d-53b4633ae41a)
 
Nos conectamos a la instancia  *WebServer* por la consola EC2
Después de conectarsejecutaremos un ping a amazon

![2 4 5](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/a7fd2ccd-260f-47db-a276-7bf8baa037eb)


### 2.5 Asegurar WebServerSubnet con una ACL de red
 En la consola de la VPC de Amazon, iremos a la página de detalles de la ACL de red asociada con *WebServerSubnet* en *LabVPC*.

Para probar si puede acceder al puerto 22 en la instancia *WebServer*, modificaremos la regla 100 de *Allow* a *Deny*. Luego, ejecutaremos el comando ``nc``.

![2 5 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/e036d9b0-ac44-4a47-a320-4335a17cf74f)

La conexión falla o se agota el tiempo, lo que indica que ya no se permite el acceso.

![2 5 2](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/f712c3bf-452b-4f2d-8d01-2bb406876b4c)
 
La conexion por http tambien debe fallar por la misma razon

![2 5 3](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/d941d734-11ac-4036-a1f2-d580d54a6071)

**Análisis:** <br>
  Las reglas de la ACL de red pueden bloquear el acceso de red incluso cuando las reglas de entrada del grupo de seguridad permiten el acceso. Los grupos de seguridad pueden bloquear el tráfico de red a nivel de instancia, sin embargo, las ACL de red pueden bloquear el tráfico a nivel de subred y, por lo tanto, ofrecen una capa adicional de seguridad.



Modificaremos la regla número 100 para permitir únicamente conexiones en el puerto 22. Luego, utilice netcat para confirmar si puede acceder al puerto 22. La prueba debe ser correcta.

![2 5 4](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/ccf74e05-adab-424f-a96b-5222a164116f)

Editaremos las reglas de entrada para la ACL de red. Agregamos una regla nueva que permita el tráfico HTTP desde cualquier lugar.

![2 5 5](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/513fa771-9cf5-4568-a5c7-b693bff920d4)

Luego, confirmaremos si el tráfico HTTP está permitido intentando acceder a la página web en la dirección IP pública del web server

![2 5 6](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/ab268476-b08d-4e2f-99b0-438c203e3a79)


### 2.6: Revisar NetworkFirewallVPC y los recursos asociados


Comprobaremos los recursos y configuraciones existentes de NetworkFirewallVPC.

![2 6 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/50564096-e6d9-4b96-a439-9949c28326d2)

Confirmamos el acceso a la instancia *WebServer2* en los puertos 80 y 22.


- Verificaremos el acceso HTTP desde el navegador. Debería ver el mensaje “¡Hola mundo desde WebServer2!”.

![2 6 2](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/073326d6-d5ac-4080-bb74-438b942faeba)

- Verificaremos el acceso SSH utilizando el comando nc en la terminal de AWS Cloud9. El intento debe ser exitoso.

![2 6 3](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/d95ba79b-56ed-4d6b-ab30-ae87ffc1159e)



 
Iniciamos un sitio web adicional que se ejecute en el puerto 8080 de la instancia *WebServer2* y pruebe el acceso.


- Accederemos mediante la consola EC2 a la instancia *WebServer2*.


- Después de conectar ejecutaremos el siguiente comando:

```BASH
python3 -m http.server 8080 &
```




- En una pestaña de navegador aparte, cargaremos la dirección IP del *WebServer2* por el puerto 8080. Veremos que la conexión fue exitosa y aparecerá el mensaje “¡Hola mundo desde WebServer2 puerto 8080!”.

Veremos que la conexión fue exitosa y aparecerá el mensaje “¡Hola mundo desde WebServer2 puerto 8080!”

![2 6 4](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/ea002593-56d5-4ecd-9ee4-f2b91e02d0c3)


### 2.7 Crear un network firewall

En la consola de Amazon de la VPC, crearemos un firewall con el nombre *NetworkFirewall* y la siguiente configuarción:

- En la consola de Amazon de la VPC, cree un firewall con el nombre NetworkFirewall.

![2 7 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/eb60ca16-eaf5-4e7f-966a-5853877aa56b)

- Asócielo con NetworkFirewallVPC. Cree el firewall en la zona de disponibilidad us-east-1a para FirewallSubnet y con el tipo de dirección IP IPv4.

![2 7 2](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/4d0bb8a3-1626-49a6-b482-ab9f986b69c9)

- Asigne un nombre a la política de firewall FirewallPolicy
![2 7 4](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/d1b3f1a9-b734-4bf1-8c1d-b80e1078fadd)


- En Protección contra la eliminación, desactive la casilla Habilitar. También para la Protección contra cambios de subred, desactive la casilla Habilitar.

![2 7 3](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/489aeb51-a885-423d-8bab-b1dd5e53998e)

- Espere a que el firewall alcance el estado de Listo antes de continuar con el siguiente paso. Este proceso tarda aproximadamente 3 minutos en completarse. 

Consejo: le recomendamos actualizar la pestaña del navegador periódicamente para conocer el estado más rápidamente.

![2 7 5](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/fb822754-6a04-4451-b4d1-48d1180e95ff)

### 2.8 Crear tablas de enrutamiento

Creamos una nueva tabla de enrutamiento con el nombre ``NetworkFirewall``. 
![2 8 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/f7f41909-da9c-4926-ad7f-5b8f7e946d43)

Editamos la tabla de enrutamiento para agregar una nueva ruta.
![2 8 2](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/912bee55-edba-45f5-9f98-c6d255fc631e)

Agregamos una asociación perimetral a ``IGW-Ingress-Route-Table`` para que la puerta de enlace de internet *NetworkFirewallIG* esté asociada con la tabla de enrutamiento.

![2 8 5](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/998cf513-6b7b-4047-8c79-65f6d93fd2c7)

Creamos otra tabla de enrutamiento en *NetworkFirewallVPC* para la subred *FirewallSubnet*.

![2 8 3](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/fa53dc0c-0e94-441f-8812-0eb0efca8389)

Creamos otra tabla de enrutamiento en *NetworkFirewallVPC* para la *Webserver2Subnet*.

![2 8 4](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/44266361-ce36-40ed-9488-d5e606c7101b)


### 2.9: Configurar el registro del network firewall


Creamos un grupo de registros de CloudWatch  

![2 9 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/2b24992d-ed86-4d50-9466-e04cce68f33d)


En la configuración del NetworkFirewall que creamos, iremos a la sección **Detalles del firewall** y configuraremos tanto el registro de tipo **Alerta** como el registro de tipo **Flujo**. Estableceremos el destino del registro para ambos tipos de registro para utilizar el grupo de registros de CloudWatch *NetworkFirewallVPCLogs*. 

![2 9 2](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/672944b9-2665-494b-b6c6-a674b0d658ec)


 

Cargamos el sitio web de la instancia *WebServer2* en el puerto 80 en una nueva pestaña del navegador para probar la configuración de registro.

![2 9 3](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/fa48aed6-e5f3-4eaf-87c9-33b08252b2ef)
 

En la consola de CloudWatch, buscaremos eventos de registro en el grupo de registros *NetworkFirewallVPCLogs*. Buscaremos las entradas de registro que resultaron de la prueba que se realizó anteriormente.

![2 9 4](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/c0969ed2-b186-4f4a-9231-87f04ae54908)


**Análisis:** <br>
  Las entradas de registro de la búsqueda deberían mostrar la dirección IP pública como src_ip (para la entrada de registro de la solicitud de entrada) o dest_ip (para la entrada de registro de la respuesta de salida). La entrada de registro de la solicitud de entrada debería mostrar el intento de cargar el sitio web en dest_port del puerto 80, y la entrada de registro de la respuesta de salida debería mostrar src_port en el puerto 80.

![2 9 5](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/9b617433-e661-4fe8-b21d-5fe327a60d60)

### 2.10 Configurar la política del firewall y probar el acceso

Iremos a la página de detalles de *NetworkFirewall* y comenzaremos a crear el grupo de reglas.

![2 10 3](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/d9cf8075-86a8-4830-8e2e-ae38584adbd1)

Y en la sección de abajo del todo donde pone Grupos de reglas con estado, le damos a Agregar grupos de reglas con estado no administradas y una vez dentro le damos a crear grupo de reglas, creamos el grupo de reglas con las reglas correspondientes y agregamos ese grupo de reglas nuevo.
 
Configuramos el grupo de reglas con estado con el nombre ``NetworkFirewallVPCRuleGroup`` y una capacidad de 100.
![2 10 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/68ceb210-9eda-418b-b943-e70b18552f6a)
![2 10 2](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/48b6dc55-9a3f-4132-afe6-3b628f540c7e)


A continuación, probamos las reglas del firewall

- En una nueva pestaña del navegador, cargamos la página web alojada en WebServer2 con la dirección IP pública. El intento debe funcionar porque la política del firewall ahora contiene una regla que permite el tráfico en el puerto TCP 80.

![2 10 4](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/a403617f-52a9-403b-9af3-1f77dac476ff)

- Ahora en el IDE de AWS Cloud9, usaremos el comando netcat para probar el acceso SSH (puerto 22) a *WebServer2*. El intento debería funcionar correctamente.

![2 10 5](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/da34e019-f622-4c46-9f1e-78029966138e)

- Nos conectaremos a *WebServer2*. El intento debería funcionar correctamente. Después de conectarse, ejecutaremos los siguientes comandos :
```bash
ping -c 3 www.amazon.com
sudo netstat -tulpn | grep -i listen
```

![2 10 6](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/fabacb02-b1d6-41a5-aa73-ba8baa3bdeed)


**Análisis:** <br>
  Los resultados del comando ping confirman que el acceso a Internet está funcionando y que se reciben respuestas a través del protocolo ICMP, que utiliza ping. Los resultados del comando netstat muestran qué puertos TCP tienen procesos en ejecución que están escuchando activamente en la instancia. Por ejemplo, el proceso sshd está escuchando en el puerto 22, y el proceso httpd está escuchando en el puerto 80. También debería ver que python3 todavía está escuchando en el puerto 8080.


En una nueva pestaña del navegador, cargamos la página web en la IP pública del *WebServer2* por el puerto 8080.

![2 10 7](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/a0777dee-e089-4029-a3ee-3d4757dddb50)
 

**Análisis:** <br>
  El intento debe fallar debido a la regla Denegar que creamos en la política del firewall de red. El servidor web sigue funcionando en el puerto 8080, el cual confirmamos con el comando netstat. Sin embargo, no puede acceder al servidor web en ese puerto debido a la regla de denegar en la política del firewall.

![2 10 8](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/3f07c0bd-0146-4610-b46b-b9d98abfc999)


## Fase 3: Asegurar los recursos AWS con AWS KMS


### 3.1: Crear una clave administrada por el cliente y configurar la rotación de claves

Crearemos una clave administrada por el cliente de AWS KMS manteniendo la configuración predeterminada, excepto por los permisos *Key administrator*  y *Key user* que se deben conceder al rol voclabs.
![3 1 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/07258d7c-5ded-4ed9-b538-73e5de03c88e)


Ahora configuraremos la rotación de claves de AWS KMS en la nueva clave para que se realice automáticamente cada año.

![3 1 2](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/1223064e-b277-48c9-8d38-fa3923f43ef1)


### 3.2: Actualizar la política de claves de AWS KMS y analizar una política de IAM

Modificaremos la política de la clave *MyKMSKey* para que permita al usuario IAM *sofia* utilizar la clave.

![3 2 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/143f8acd-9120-4ba3-a1ee-622f7f5346a0)

**Análisis:** <br>
 La política permite el control total de todos los buckets de S3 dentro de la cuenta y otorga la capacidad de cifrar y descifrar objetos. Esta política está adjunta al grupo de IAM *FinancialAdvisorGroup*, del cual el usuario *sofia* es miembro. 


###  3.3: Usar AWS KMS para cifrar datos en Amazon S3


Cambiaremos la configuración de cifrado en el bucket de S3 *data-bucket* para que el bucket utilice el cifrado *SSE-KMS*.

![3 3 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/1e3638c5-58a1-4e0f-a64b-4ee6c4a350de)

![3 3 2](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/70bbb9c2-6b9c-48da-a5f6-e7628c5cec85)

Crearemos un nuevo archivo .csv que usaremos para probar el cifrado. 

![3 3 3](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/3d550ab6-2182-4c99-bba3-cbdd0ba230c6)

Ahora cargaremos este archivo desde la cuenta IAM *sofia*.

![3 3 4](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/5400b2a9-9fcc-4623-88a0-0fe7ee9294aa)


**Análisis:** <br>
  La carga se realizó correctamente porque *sofia* tiene permisos para cargar objetos, lo cual se le concedió a través de la política de bucket que rige sobre *data-bucket*. Ella también tiene permisos por una política de IAM para usar claves de AWS KMS. Finalmente, la clave de AWS KMS específica que utiliza el *data-bucket* para cifrar los datos almacenados en él tiene una política adjunta que permite que el usuario *sofia* use la clave. La combinación de estas tres configuraciones de seguridad le permite al usuario completar la acción.



Como *sofia*, intentaremos abrir o descargar el archivo *.csv*. Podemos hacerlo sin problema.

![3 3 5](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/3b9102df-fd02-4fb5-9117-7b699c3633be)

Ahora iniciaremos sesión como el usuario *paulo* e intentaremos abrir o descargar el objeto *.csv*. El intento debería fallar.

![3 3 6](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/919e6286-9751-49da-909a-d88ac3fd8b35)


**Análisis:** <br>
  Esto demuestra cómo el cifrado de AWS KMS proporciona una capa adicional de seguridad más allá de la seguridad que ofrecen las políticas de bucket de S3 y las políticas de IAM. Sofia tiene permisos para abrir el archivo, pero Paulo no. Paulo sí tiene permiso para acceder al bucket y descargar otros objetos del bucket, otorgado en la política del bucket de S3 y en la política de IAM adjunta al grupo de IAM del cual es miembro. Sin embargo, la política de IAM no le otorga a Paulo el acceso al servicio AWS KMS que tiene Sofia. En el punto 3.2, agregamos a Sofía a la política de claves KMS utilizada por el *data-bucket*, pero no agregamos a Paulo. Debido a estas configuraciones de seguridad combinadas, Paulo no puede ver el archivo cifrado.  
 

### 3.4: Usar AWS KMS para cifrar el volumen raíz de una instancia de EC2

Ahora crearemos una nueva instancia de EC2 con la siguiente configuración:

- Nombre de la instancia ``EncryptedInstance``
- *Amazon Linux* 2 AMI como la AMI y *t2.micro* como el tipo de instancia.

- Para el par de claves: seleccione *vockey*.

- Edite la configuración de red e impleméntela en la VPC *NetworkFirewallVPC* en la subred *WebServerSubnet2*. - Utilice el grupo de seguridad existente *WebServer2SecurityGroup*.

- En la configuración **Configuración de almacenamiento**, seleccionaremos la opción **Avanzado** y **Cifrar** el volumen **Raíz de AMI** con *MyKMSKey*.

![3 4 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/78a6e5f5-8a54-4394-bf81-a5a0a315cb06)

- En **Detalles avanzados**, asigne *WebServerInstanceProfile* como el perfil de instancia IAM.

![3 4 2](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/36487f50-73b6-460a-8c2c-73fbb2b47028)

En la página de detalles de *Instancia de cifrado* , seleccionamos la pestaña **Almacenamiento** y verificamos que el volumen de raíz de la instancia esté cifrado.

![3 4 3](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/46a2b15f-bb1a-4eb4-b9e8-8f40b02cc6bc)


### 3.5: Usar cifrado de sobre de AWS KMS para cifrar datos en su lugar

Nos conectamos a *WebServer2* y crearemos un archivo para cifrar más tarde:

```bash
echo "Let's encrypt these file contents. Sensitive data here." > data_unencrypted.txt
cat data_unencrypted.txt
 ```

Utilizaremos la AWS CLI para generar una clave de datos a partir de la clave de AWS KMS:


- En la sesión de la instancia de EC2 Connect de *WebServer2*, ejecutaremos el siguiente comando para probar el acceso a AWS KMS:
- 
```bash
aws kms list-keys
```

El comando devuelve una lista de claves de AWS KMS en la cuenta.

![3 5 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/5cb887a9-ad2d-4c2c-9570-aa558cedd739)

A continuación, ejecutaremos los siguientes comandos para generar *una clave de datos* para MyKMSKey, la guardaremos en una variable de bash y luego mostramos los detalles de la *clave de datos* en un formato JSON legible:

```bash
result=$(aws kms generate-data-key --key-id alias/MyKMSKey --key-spec AES_256)
echo $result | python3 -m json.tool
```

![3 5 2](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/7b3aa074-10fa-4d38-89f3-6933fee8e744)

Ahora guardaremos la* clave de datos* en el disco:

- Para exportar el valor de CiphertextBlob del resultado y guardarlo en un archivo de texto en formato codificado en base64, ejecute los siguientes comandos:

```bash
dk_cipher=$(echo $result| jq '.CiphertextBlob' | cut -d '"' -f2)
echo $dk_cipher
echo $dk_cipher | base64 --decode > data_key_ciphertext
```

![3 5 3](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/c0c67107-815d-415a-8592-beb772ff96ce)


- Para verificar que la *clave de datos* se almacene en un formato cifrado (no legible por humanos), ejecute el siguiente comando:
```bash
cat data_key_ciphertext
```

![3 5 4](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/042f387d-84d1-4dae-8ec7-99c954207b49)

- Volvemos a ejecutar el comando anterior, pero esta vez también guardando el resultado en un archivo en formato codificado en base64:
```bash
aws kms decrypt --ciphertext-blob fileb://./data_key_ciphertext --query Plaintext --output text | base64 --decode > data_key_plaintext_encrypted
 ```

Usaremos la *clave de datos* para cifrar el archivo que creó anteriormente.

Para cifrar el archivo de *datos_unencrypted.txt* que se creó en el paso anterior, ejecutamos el siguiente comando:
```bash
openssl enc -aes-256-cbc -salt -pbkdf2 -in data_unencrypted.txt -out data_encrypted -pass file:data_key_plaintext_encrypted
```
Para intentar leer el archivo, ejecutamos el siguiente comando:
```bash
cat data_encrypted
```

![3 5 5](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/7c324785-be93-4b0d-ad5f-103b2a6f43be)

Ahora eliminaremos la version desencriptada del archivo con el comando:

```bash
rm data_unencrypted.txt
```
 

Descifraremos el archivo para demostrar que los datos son recuperables.

- Para descifrar datos y guardarlos en un nuevo archivo llamado *data_decrypted*, ejecutaremos el siguiente comando:
```bash
openssl enc -d -aes-256-cbc -pbkdf2 -in data_encrypted -out data_decrypted.txt -pass file:./data_key_plaintext_encrypted
```

Para imprimir los resultados y garantizar que los datos son ahora legibles, ejecutaremos el siguiente comando:
```bash
cat data_decrypted.txt
```
Veremos el texto del archivo original *data_unencrypted.txt*.

![3 5 6](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/278566dc-dbe3-4fce-8637-22a199a7755f)


### 3.6: usar AWS KMS para cifrar datos confidenciales en Secrets Manager

En la consola de Secrets Manager, creamos un nuevo secreto de tipo *Otro tipo de secreto*.

- Asignamos una clave de ``secret`` con el valor ``my secret data``

- Lo cifraremos con su clave **MyKMSKey** y nombre del secreto ``mysecret``.

![3 6 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/ad2398eb-c141-4745-a762-68b5e4797002)

Nos conectaremos a la instancia *WebServer2* y luego utilizaremos la consola para recuperar el secreto.

![3 6 2](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/185fc4d8-3ddd-4dc0-8ec7-8589414761b0)

## Fase 4: supervisión y registro


### 4.1: Usar CloudTrail para registrar las llamadas a la API de Amazon S3

Crearemos una pista CloudTrail con las siguientes características:


-   Nombre al registro de seguimiento `data-bucket-reads-writes`

-   Almacenará los registros en el bucket de S3 existente *cloudtrail-logs*.

-   Deshabilitaremos el cifrado SSM-KMS.

 -   Registreará tanto eventos de administración como eventos de datos en la pista.

-   Para los eventos de datos, registrará todos los eventos de S3.

![4 1 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/04f0738e-72b7-44ab-a3c3-c497763bcbcb)

![4 1 2](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/5385df28-22d9-47b1-89b0-72e2a091af45)

  Crearemos un archivo llamado `customer-data.csv`.

Cargamos el archivo *customer-data.csv* en el bucket *data-bucket*.

Después de cargar el archivo, lo abrimos en la consola de Amazon S3.

Utilizaremos la consola de CloudTrail para crear una tabla de Athena que describa el formato de los datos en el bucket de S3 ``cloudtrail-logs``.

![4 1 7](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/6e0350d6-e9e0-457c-9397-fb99a5566cb6)


**Análisis:** <br>
Se genera una consulta de creación de tabla externa *CREATE EXTERNAL TABLE* en Athena. Cuando se ejecute la consulta en el siguiente paso, se creará la tabla. La tabla definirá la estructura de los datos que se escriben en el bucket de S3 ``cloudtrail-logs`` para que posteriormente se puedan realizar consultas sobre ellos. En esta tarea, se utilizará Athena para analizar los registros de CloudTrail de la misma manera que utilizó Athena para analizar el registro a nivel de objetos de S3 en la fase 1.

Crearemos y ejecutaremos una consulta de Athena para recuperar los datos de registro de eventos de CloudTrail cuando se cargó el archivo *customer-data.csv* en Amazon S3.

 -  En la consola de Athena, selecciona,ps **Vista previa**  para ver la tabla de registros de CloudTrail.

- Verificaremos que aparezcan 10 filas de datos en la sección **Resultados**.

![4 1 5](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/e80b25f0-2d1d-41ee-b416-26c16d1b0952)


-   Ejecutaremos la consulta que se muestra a continuación en una nueva pestaña:
```sql
SELECT eventtime, useridentity.principalid, requestparameters, eventnam
FROM <table name>   
WHERE   
 eventname in ('PutObject') AN 
 requestparameters LIKE '%customer-data.csv%   
limit 10;
```

![4 1 6](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/cb66a3cd-be3b-4cfa-96c7-dde796f5732d)


**Análisis:**<br>
 Observamos que puede identificar el usuario que realizó la acción "PutObject" en la columna **principalid**, en los resultados de la consulta. La fecha y hora en que el archivo se escribió en Amazon S3 también se incluyen en los resultados. La columna **requestparameters** contiene muchos detalles, como el nombre del bucket y el nombre del objeto que se cargó. Un especialista en seguridad podría utilizar esta información para comprender más acerca del evento. Esta información detallada de auditoría ayudará a AnyCompany Financial con la supervisión y el cumplimiento normativo

### 4.2: usar Registros CloudWatch para supervisar registros seguros


Creamos un grupo de registros de CloudWatch llamado `EncryptedInstanceSecureLogs` con la configuración predeterminada.

![4 2 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/7c47f677-78c9-45df-bdde-f6b4f1b4639c)


Nos conectaremos a EncryptedInstance.

 Después de conectarnos, ejecutaremos los siguientes comandos para instalar el agente de CloudWatch y un daemon de Linux llamado collectd, que el agente de CloudWatch utilizará:
 ```bash
 sudo yum install -y amazon-cloudwatch-agent
 sudo amazon-linux-extras install -y collectd
 ```

Descargamos y configuramos un archivo JSON que proporcione detalles de configuración para el agente de CloudWatch.

-   Para descargar el archivo de plantilla, ejecutaremos el siguiente comando:
```bash
sudo wget https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-200-ACCAP6-91948/capstone-6-security/s3/config.json -P /opt/aws/amazon-cloudwatch-agent/bin/
```
![4 2 2](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/b9ad6ece-836a-4222-8d54-b94033878b8b)

-   Para imprimir el contenido del archivo de plantilla y poder ver qué especifica, ejecute el siguiente comando:
```bash
sudo cat /opt/aws/amazon-cloudwatch-agent/bin/config.json
```
![4 2 3](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/6731d112-6d56-45b6-b55a-b1d6660a73c6)


**Análisis:** <br>
El archivo indica al agente de CloudWatch que recopile las entradas de registro del registro de *seguridad* estándar de Linux, que se encuentra en la carpeta /var/log, en la instancia *EncryptedInstance*. Los registros que se encuentren allí serán reenviados al grupo de registros de CloudWatch *EncryptedInstanceSecureLogs*. A medida que se recopilan entradas, se escribirán en nuevos flujos de registro.

Iniciaremos el agente de CloudWatch y confirme que está en funcionamiento.

-   Para ejecutar el agente, ejecutaremos el siguiente comando:
```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -s -c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json
```
![4 2 4](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/9fbfc84b-8638-4f52-8bce-ed3a735581ca)


-   Para verificar el estado de CloudWatch, ejecutaremos el siguiente comando:
```bash
sudo service amazon-cloudwatch-agent status
```
La salida debería indicar que el agente está *activo* y *en ejecución*.

![4 2 5](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/c375b3a4-95b6-44ab-b4b3-68bdf49b3674)


-   Para confirmar que el agente de CloudWatch puede comunicarse con el servicio de CloudWatch en la cuenta de AWS, ejecutamos el siguiente comando:
```bash
sudo cat /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log
```
La salida debería incluir una línea hacia el final que dice "[logagent] canalizando el registro desde EncryptedInstanceSecureLogs/EncryptedInstanceSecureLogs-...(/var/log/secure) a cloudwatchlogs...".

![4 2 6](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/d05840c8-6dd7-4f23-ac0f-4d6fb0779fad)


-   Para seguir  el archivo */var/log/secure* y poder supervisar los registros que se crearán en el siguiente paso, ejecutaremos el siguiente comando:
```bash
sudo tail -f /var/log/secure
```
-   Mantendremos la pestaña de la instancia de EC2 Connect abierta y continúe con el siguiente paso.

Creamos algunos registros de seguridad al conectar correctamente y luego fallar en la conexión a la instancia *EncryptedInstance* a través de SSH desde el Cloud9 IDE.

-   Descargaremos el archivo PEM desde el enlace **AWS Details** que se encuentra arriba de estas instrucciones del laboratorio.

-   Cargamos el archivo PEM desde su equipo a su AWS Cloud9 IDE con la opción **File** > **Upload Local Files** (Archivo > Cargar archivos locales).


-   En el terminal bash de AWS Cloud9, ejecutaremos los siguientes comandos:
```bash
chmod 400 labsuser.pem
ssh -i labsuser.pem ec2-user@EncryptedInstance-public-IP
```
La conexión debería establecerse correctamente. En la sesión de EC2 Instance Connect, debería ver que se registraron líneas en el archivo */var/log/secure* cuando se ejecutaron los comandos anteriores.

![4 2 7](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/676d0d64-f35d-4e46-9ca3-b061887d56c4)

![4 2 8](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/07e020ed-7ed2-47db-806c-9c6e6a18baa8)

 -   En la terminal bash de AWS Cloud9, ejecutaremos los siguientes comandos para desconectarse de la sesión SSH y luego intentaremos conectarsnos con un nombre de usuario que no sea válido:
```bash
exit
ssh -i labsuser.pem ubuntu@EncryptedInstance-public-IP
```
- El intento de conexión falla con un mensaje de "Permission denied" (Permiso denegado).

![4 2 9](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/1666c50f-388c-4c09-9fd5-aca7574d414d)


**Análisis:** <br>
Intentamos conectarnos a la instancia con el nombre de usuario *ubuntu*, que no existe en esta instancia de Amazon Linux. Esto resulta en un intento de conexión fallido, que también se registra en */var/log/secure*.

![4 2 10](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/1a254a89-e9ca-45b4-b6f9-81841c8e2491)


Verificamos que los registros seguros se estén escribiendo en el grupo de registros de CloudWatch.

-   Buscaremos el grupo de registros de CloudWatch *EncryptedInstanceSecureLogs*.

-   Abriremos el flujo de registro más reciente.

![4 2 11](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/498f9f93-dde4-46a4-9f36-b3844127a44b)


### 4.3: crear una alarma de CloudWatch para enviar notificaciones de incidentes de seguridad

Iremos al grupo de registros de CloudWatch *EncryptedInstanceSecureLogs* y crearemos un filtro métrico con las siguientes características:

 -   Patrón de filtro: `"Invalid user"`.
 -   Nombre del filtro: `Not valid users`
 -   Espacio de nombres de métrica: `secure`
 -   Nombre de la métrica: `NotValidUsers`
 -   Valor de métrica: `1`
 -   Valor predeterminado: `0`
 -   Unidad: **Cuenta**

![4 3 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/2a322998-5bc8-4b53-ab95-c55e77cb2750)

Creamos una alarma de CloudWatch a partir del filtro métrico que acaba de crear.

-   En la página de detalles del grupo de registros *EncryptedInstanceSecureLogs*, en la pestaña **Filtros de métricas**, seleccionamos la casilla de verificación del filtro métrico **Not valid users** .
-   Creamos una alarma de CloudWatch, con las siguientes características:
    -   Periodo: *1 day* 
    -   Condición: cuando NotValidUsers sea *mayor o igual a 5*.
    -   Notificación: creamos un nuevo tema de Amazon Simple Notification Service con el nombre del tema `Not_valid_users_exceeding_limit` y configuramos las notificaciones para que se le envíen por correo electrónico.

![4 3 2](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/390b6292-66b3-451b-8b72-58bc77ca006d)

    -   Asignamos un nombre a la alarma `Not valid users exceeding limit on EncryptedInstance` con la siguiente descripción `Not valid access attempts over SSH to the EncryptedInstance server have exceeded 4 in the last 24 hours.`

![4 3 3](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/572a57ed-75de-416a-b2e5-09d0d2293008)

![4 3 4](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/0f9b4ca9-4bdd-433c-a1cf-ae198f7f537c)


Vamos a la bandeja de entrada del correo electrónico que ingresamos. Veremos un correo electrónico de notificaciones de AWS. En el correo electrónico, seleccionamos el enlace **Confirm subscription** (Confirmar suscripción).

![4 3 5](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/7f7e5cf3-5ca5-4398-89e1-7dd6171d22e3)

Para probar la alarma, volvemos al IDE de AWS Cloud9. Ejecutaremos al menos cinco intentos de acceso SSH no válidos para conectar a la dirección IP pública de la instancia *EncryptedInstance* a través de SSH.

![4 3 6](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/89087a5a-71fb-4812-83ad-1d672122418e)


En la consola de CloudWatch, en el último flujo de registros para el grupo de registros *EncryptedInstanceSecureLogs*, filtraremos los eventos de registro para `Invalid user`.

Verificamos que al menos cinco eventos sean devueltos y que todos hayan ocurrido en las últimas 24 horas. Esto indicará que se ha alcanzado el umbral de la alarma.

![4 3 7](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/972ef35c-add2-4ba6-83fc-637627fc8868)

En el área de Alarmas de la consola de CloudWatch, confirmaremos que la alarma *Invalid users* tenga el estado *Con alarma*.

![4 3 8](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/465f85e8-9d88-4579-adbe-59835d0c27dd)

Revisaremos el correo electrónico para confirmar la recepción de una notificación de que se cruzó el umbral de la alarma.

![4 3 9](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/15b34c1a-9947-4e71-b6a0-711f3d3fe06e)

### 4.4: Configurar AWS Config para evaluar la configuración de seguridad y corregir la configuración de los recursos AWS


Revisaremos los recursos existentes que utilizará en esta tarea.
-   En la consola de IAM, revise los siguientes roles:

     -   **AWSConfigRole:** El rol otorga permisos que necesitará para configurar AWS Config.

![4 4 1](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/2ebd5eb1-f20e-40fa-b3dd-14c0716fa272)

    -   **SSMAutomationRole:** Este es el rol que AWS Systems Manager utilizará cuando realice acciones de corrección con una regla administrada de AWS Config que se utilizará.

![4 4 2](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/bc1b78a6-9697-4dfb-afe7-d19496a82287)

-   En la consola de Amazon S3, observamos el bucket **aws-config**. AWS Config utilizará este bucket con fines de registro.

![4 4 3](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/41158515-81ac-4353-bd88-ae3094c4c19b)

Crearemos un nuevo bucket de S3 con el nombre `compliance-bucket-unique-ID` en el que `unique-ID` sea la ID única que contenga todos los otros buckets en la cuenta.

![4 4 4](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/0fddebb6-7548-4df3-b455-8ec6e8f5a058)


Habilitaremos la propiedad del objeto en el bucket *s3-objects-access-log*.

-   Vamos a la consola de Amazon S3.

-   En la lista de buckets, seleccionamos el enlace para el bucket **s3-objects-access-log**.

-   En la pestaña **Permissions** , vamos hasta la sección **Object Ownership**  y seleccionamos **Edit** .

-   Seleccionamos **ACL habilitadas**.

-   Seleccionaremos la casilla de verificación del enunciado que dice "I acknowledge that ACLs will be restored" y luego seleccione **Guardar cambios**.

![4 4 5](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/4b98133a-debd-46bd-b185-be9a6dfda734)

Nos dirigimos a la consola de AWS Config y seleccionams **Introducción**.

Configure AWS Config con las siguientes características:

 -   Registrará todos los recursos actuales y futuros compatibles en la región *us-east-1*.

 -   Para el rol de AWS Config, utilizará el rol existente *AWSConfigRole*.
 -   Para el método de entrega, especificamos el bucket existente *aws-config*.
-   No seleccionamos ninguna regla administrada.

En la consola de AWS Config, agregamos una regla administrada de AWS.

![4 4 6](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/39824987-d8a5-4b73-8f43-bd7c1127f4d5)

Confirmaremos que la regla *s3-bucket-logging-enabled* que definimos encuentra los recursos que están en el alcance. Además, confirmaremos que *compliance-bucket* se marque como no conforme.

-   Abriremos la página de detalles de la regla *s3-bucket-logging-enabled*.

-   Ahora esperaremos hasta poder ver los buckets de S3 enumerados en la sección **Resources in scope** de la página.
       
    -   El *compliance-bucket* se marca como *Noncompliant*.

![4 4 7](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/743dfccf-2740-4d8e-b91c-27bb1a847fd3)

    -   Seleccionaremos el enlace **ID** para el *compliance-bucket*, y luego  **Administrar recurso**. En la pestaña **Propiedades**, verificaremos que el registro de acceso al servidor esté deshabilitado.

        Esto explica por qué el bucket se marcó como no conforme.

![4 4 8](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/ad0b66bf-1c3b-4bb9-a85b-f0e999bd9e19)

Administramos la configuración de corrección manual para la regla *s3-bucket-logging-enable*.

 -   Regrese a la pestaña del navegador donde está abierta la Consola de configuración de AWS.

-   En el panel de navegación, seleccionamos **Reglas** .
-   Seleccionamos el enlace a la regla **s3-bucket-logging-enable**.
-   Seleccionamos **Acciones**  > **Administrar corrección** y configuraremos lo siguiente:
    -   Seleccionaremos el método de corrección: **Corrección Manual** .
    -   Seleccionaremos la acción de corrección: **AWS-ConfigureS3BucketLogging**.

![4 4 9](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/58648742-7eb5-452f-ab0f-76979f13b91e)


    -   Parámetro de ID de recurso: **BucketName**

    -   GrantedPermission: `FULL_CONTROL`

     -   GranteeType: `CanonicalUser`


    -   TargetBucket: `s3-objects-access-log-uniqueID`.


    -   GranteeId: escribiremos el ID canónico de su cuenta de AWS. Para encontrar este valor:

        -   Abrimos la consola de Amazon S3.

        -   Seleccionamos el enlace **compliance-bucket**.

        -   En la pestaña **Permisos**,  nos desplazamos hacia abajo hasta la **Lista de Control de Acceso (ACL)** .

        -   Copiaremos el valor del **ID canónico**.

    -   AutomationAssumeRole: escribiremos el ARN del *SSMAutomationRole*. Para encontrar este valor:

        -   Abriremos la pestaña de IAM.

        -   En el panel de navegación, seleccionamos **Roles**.

        -   Seleccione el **SSMAutomationRole**.

        -   En la sección **Resumen** (Resumen) de la página, copiamos el valor del ARN.

    -   **Guardar los cambios**.

![4 4 10](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/fd6b4184-2d0f-474e-a9cb-ac1d002964ad)



Ahora ejecutaremos la acción de corrección de AWS Config para habilitar el registro de objetos en el *compliance-bucket*.

-   En la página de detalles de la regla **s3-bucket-logging-enabled**, iremos a la sección **Recursos dentro del ámbito**.

-   Seleccionaremos el botón de radio para el **compliance-bucket** y luego **Solucionar**.

     El estado cambiará a *Action execution queued*. Esperaremos un minuto y hareoms click en actualizar. El estado debería cambiar pronto a *Action executed successfully*.


Confirmaremos que el registro de acceso al servidor está habilitado en el bucket *compliance-bucket*.

![4 4 11](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-Cloud-Security-Builder-/assets/122311196/273e5cc0-7833-4d98-aa93-131f8e38b8d7)
