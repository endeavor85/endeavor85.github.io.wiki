In order to have type-safe queries you must generate and use a metamodel of your JPA entities.

## Using Dali (Suggested Method)

Using Dali (part of the Eclipse Web Tools Platform), the metamodel can be auto-generated and included in your project.  The metamodel classes will be generated and placed in a source folder which is added to the project.  Then JPA queries can reference the metamodel classes to achieve some type-safety.

> Make sure the project is using JPA version 2.0 or later.

1. Open the project properties in Eclipse and select **Java Build Path**.
1. Click **Add Folder..** and create a folder named `generated`.
1. Now select **JPA** from the project properties on the left.
1. Near the bottom, locate **Canonical metamodel (JPA 2.0)**.
1. For **Source folder**, select the newly-created `generated` folder from the dropdown.
1. Press **OK**.

That's it!  The project should automatically be rebuilt, and the metamodel should now appear in the `generated` source folder.

> If you notice some associations missing from the metamodel classes, be sure to annotate them with some JPA annotation in the class file.

## Using CanonicalModelProcessor with Maven (Older Method)

Using the `maven-processor-plugin` you can generate the metamodel sources then use them when building JPA queries.

Reference: http://blog.jonasbandi.net/2011/09/using-jpa-metamodel-annotation.html

Add the following elements to your `pom.xml`.

add to `<dependencies>`:
```xml
<dependency>
  <groupId>org.eclipse.persistence</groupId>
  <artifactId>org.eclipse.persistence.jpa.modelgen.processor</artifactId>
  <version>2.5.1</version>
</dependency>
```

add to `<plugins>`:
```xml
<plugin>
  <groupId>org.bsc.maven</groupId>
  <artifactId>maven-processor-plugin</artifactId>
  <version>2.2.4</version>
  <executions>
    <execution>
      <id>process</id>
      <goals>
        <goal>process</goal>
      </goals>
      <phase>generate-sources</phase>
      <configuration>
        <outputDirectory>${project.build.directory}/generated-sources/metamodel</outputDirectory>
        <compilerArguments>
          -Aeclipselink.persistencexml=${project.basedir}/src/main/java/META-INF/persistence.xml
        </compilerArguments>
        <processors>
          <processor>org.eclipse.persistence.internal.jpa.modelgen.CanonicalModelProcessor
          </processor>
        </processors>
      </configuration>
    </execution>
  </executions>
</plugin>
```

Now configure Eclipse' java compiler to include the EclipseLink annotation processors.

1. Open the project's properties and navigate to `Java Compiler` -> `Annotation Processing`.
1. Check to enable all of the following:
    * **Enable project specific settings**
    * **Enable annotation processing**
    * **Enable processing in editor**
1. Use `generated` as the **Generated source directory**.
1. Add the **Processor option**: `eclipselink.persistencexml=../../src/main/java/META-INF/persistence.xml` (relative to the class output directory, e.g. `target/classes`)
1. Navigate back to `Java Compiler` -> `Annotation Processing` -> `Factory Path`.
1. Check to **Enable project specific settings**.
1. Add the following:
    * `M2_REPO/org/eclipse/persistence/eclipselink/2.5.1/eclipselink-2.5.1.jar`
    * `M2_REPO/org/eclipse/persistence/javax.persistence/2.0.3/javax.persistence-2.0.3.jar`
    * `M2_REPO/org/eclipse/persistence/org.eclipse.persistence.jpa.modelgen.processor/2.5.1/org.eclipse.persistence.jpa.modelgen.processor-2.5.1.jar`
1. Close the project properties dialog and rebuild the project to see the generated metamodel (located in the `generated` folder).