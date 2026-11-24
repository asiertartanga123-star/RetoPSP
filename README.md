# RetoPSP

Proyecto Maven multimódulo con el cliente JavaFX y el servidor separados:

- `cliente`: aplicación de escritorio JavaFX.
- `servidor`: aplicación servidor.

Cada módulo contiene su propio `pom.xml` y código Java bajo `src/main/java`.
La versión de Java configurada es Java 16 y JavaFX 17.0.10.

Desde la raíz del proyecto, compila ambos módulos con:

```shell
mvn package
```

Para ejecutar el cliente JavaFX:

```shell
mvn -pl cliente javafx:run
```

Para ejecutar el servidor:

```shell
mvn -pl servidor exec:java -Dexec.mainClass=es.retops.servidor.Servidor
```