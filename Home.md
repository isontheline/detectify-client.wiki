# detectify-client
## Maven
```
nano ~/.m2/settings.xml
<servers><server><id>github</id><username>isontheline</username><password>${GH_TOKEN_DETECTIFY_CLIENT}</password></server></servers>
mvn deploy -Dregistry=https://maven.pkg.github.com/isontheline -Dtoken=$GH_TOKEN_DETECTIFY_CLIENT
```