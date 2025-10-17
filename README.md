### Escuela Colombiana de Ingeniería
### Arquiecturas de Software

---

### Juan David Zambrano Gonzalez

---

# Tutorial REDIS Publish Subscribe

La idea de este tutorial es usar REDIS como una message broker que implementa el servicio de publishsubscribe. Concretamente vamos a implementar la siguiente arquitectura. En esta arquitectura un productor envía varios mensajes que se replican a los escuchadores ("listeners") que están escuchando en el tópico especificado. Para crear la aplicación usaremos el framework de aplicaciones empresariales Spring.

![alt text](img/image.png)

## Parte 1. Prepare una aplicación MAVEN.

Utilice el siguiente comando para crear una aplicación MAVEN desde la línea de comandos.

    mvn archetype:generate -DgroupId=co.edu.escuelaing.arsw-DartifactId=Publish-Subscribe-Redis -
    DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false

## Parte 2. Configure el POM.

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>co.edu.escuelaing.arsw</groupId>
  <artifactId>Publish-Subscribe-Redis</artifactId>
  <packaging>jar</packaging>
  <version>1.0-SNAPSHOT</version>
  <name>Publish-Subscribe-Redis</name>
  <url>http://maven.apache.org</url>
  <dependencies>
    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>3.8.1</version>
      <scope>test</scope>
    </dependency>

    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-data-redis</artifactId>
      <version>2.3.1.RELEASE</version>
    </dependency>
    <dependency>
      <groupId>javax.inject</groupId>
      <artifactId>javax.inject</artifactId>
      <version>1</version>
      <type>jar</type>
    </dependency>

  </dependencies>
</project>
```

## Parte 3. Cree la aplicación.

Creamos la aplicacion con las clases y el codigo indicado en el documento.

![alt text](<img/image copy.png>)


## Parte 4. Ejecute la aplicación

Para ejecutar la aplicación necesita una instancia de REDIS corriendo. En este tutorial usaremos una instancia
ejecutándose en una instancia local de Docker. Para instalar REDIs en docker use el siguiente comando:

```docker run --name some-redis -p 45000:6379 -d redis```

Ejecutamos el comando anterior obteniendo:

![alt text](<img/image copy 2.png>)

Y luego corremos la aplicacion con:
```mvn spring-boot:run```

![alt text](<img/image copy 3.png>)

![alt text](<img/image copy 4.png>)

![alt text](<img/image copy 5.png>)