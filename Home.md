Welcome to the DramaNLP wiki!


## Pipeline use

### Running SNAPSHOT version outside of Eclipse

Add `-DskipTests` if it needs to be faster ... 

```
DramaNLP$ mvn install  -DskipTests
DramaNLP$ cd de.unistuttgart.ims.drama.main
de.unistuttgart.ims.drama.main$ make package
de.unistuttgart.ims.drama.main$ make run-XX
```