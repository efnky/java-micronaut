# java-micronaut 🔴

Micronaut (Netty) REST app, built with **Maven**. Port set via `micronaut.server.port=8080`.

## Expected on deploy
`pom.xml` içinde `micronaut` → **Framework=Micronaut** ✓. ANCAK port regex'i yalnız `server.port=N` yakalar; **`micronaut.server.port` regex'e UYMAZ** → AI fallback. Doğrula: AI doğru portu (8080) veriyor mu yoksa EXPOSE zorunlu mu? Buildpack shaded runnable jar'ı çalıştırır.

## Run
```bash
mvn package
java -jar target/java-micronaut-1.0.0.jar   # serves on :8080
```

Pinned: Micronaut 4.7.1, Java release 21.
