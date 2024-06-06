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
### 1.6 Revisar el informe de inventario S3 con S3 Select

