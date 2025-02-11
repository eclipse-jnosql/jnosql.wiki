### Organization

Eclipse Foundation

### Implementation

**Eclipse JNoSQL** 1.1.4: https://github.com/eclipse-jnosql/jnosql/releases/tag/1.1.4

### Specification

Jakarta NoSQL 1.0

### Technology Compatibility Kit (TCK)

Jakarta NoSQL 1.0: https://download.eclipse.org/nosql/1.0/

### Technology Compatibility Kit (TCK) Validation

```
shasum -a256   nosql-1-0-0-tck.zip
72a9452159f5643c5c4b0d726f8a985a95012556bb52066e8da4ec9d6a1897d6  nosql-1-0-0-tck.zip
```

## Additional Specification Requirements

None


## Java Runtime(s)


```
openjdk version "17.0.4.1" 2022-08-12 OpenJDK Runtime Environment Temurin-17.0.4.1+1 (build 17.0.4.1+1) OpenJDK 64-Bit Server VM Temurin-17.0.4.1+1 (build 17.0.4.1+1, mixed mode

Java version: 21.0.5, vendor: Eclipse Adoptium, runtime: /Users/otaviosantana/.sdkman/candidates/java/21.0.5-tem
Default locale: en_US, platform encoding: UTF-8
OS name: "mac os x", version: "15.3", arch: "aarch64", family: "mac"

```

### Technology Compatibility Kit (TCK) Results

```
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running jakarta.nosql.tck.basic.BasicConverterFieldTemplateTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 3.281 s -- in jakarta.nosql.tck.basic.BasicConverterFieldTemplateTest
[INFO] Running jakarta.nosql.tck.basic.BasicEnumFieldTemplateTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.108 s -- in jakarta.nosql.tck.basic.BasicEnumFieldTemplateTest
[INFO] Running jakarta.nosql.tck.basic.BasicIterableEntityTemplateTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.209 s -- in jakarta.nosql.tck.basic.BasicIterableEntityTemplateTest
[INFO] Running jakarta.nosql.tck.basic.BasicTemplateInheritanceTest
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.092 s -- in jakarta.nosql.tck.basic.BasicTemplateInheritanceTest
[INFO] Running jakarta.nosql.tck.basic.BasicTemplateMappedSuperclassTest
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.068 s -- in jakarta.nosql.tck.basic.BasicTemplateMappedSuperclassTest
[INFO] Running jakarta.nosql.tck.basic.BasicTemplateRecordTest
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.062 s -- in jakarta.nosql.tck.basic.BasicTemplateRecordTest
[INFO] Running jakarta.nosql.tck.basic.BasicTemplateTest
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.054 s -- in jakarta.nosql.tck.basic.BasicTemplateTest
[INFO] Running jakarta.nosql.tck.delete.DeleteFieldConvertTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.064 s -- in jakarta.nosql.tck.delete.DeleteFieldConvertTest
[INFO] Running jakarta.nosql.tck.delete.DeleteRecordTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.088 s -- in jakarta.nosql.tck.delete.DeleteRecordTest
[INFO] Running jakarta.nosql.tck.delete.DeleteTemplateInheritanceTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.127 s -- in jakarta.nosql.tck.delete.DeleteTemplateInheritanceTest
[INFO] Running jakarta.nosql.tck.delete.DeleteTemplateMappedSuperclassTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.069 s -- in jakarta.nosql.tck.delete.DeleteTemplateMappedSuperclassTest
[INFO] Running jakarta.nosql.tck.delete.DeleteTemplateTest
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.071 s -- in jakarta.nosql.tck.delete.DeleteTemplateTest
[INFO] Running jakarta.nosql.tck.select.SelectEnumTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s -- in jakarta.nosql.tck.select.SelectEnumTest
[INFO] Running jakarta.nosql.tck.select.SelectFieldConvertTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.040 s -- in jakarta.nosql.tck.select.SelectFieldConvertTest
[INFO] Running jakarta.nosql.tck.select.SelectMappedSuperclassTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.083 s -- in jakarta.nosql.tck.select.SelectMappedSuperclassTest
[INFO] Running jakarta.nosql.tck.select.SelectNegateTemplateTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.072 s -- in jakarta.nosql.tck.select.SelectNegateTemplateTest
[INFO] Running jakarta.nosql.tck.select.SelectRecordTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.044 s -- in jakarta.nosql.tck.select.SelectRecordTest
[INFO] Running jakarta.nosql.tck.select.SelectTemplateInheritanceTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.077 s -- in jakarta.nosql.tck.select.SelectTemplateInheritanceTest
[INFO] Running jakarta.nosql.tck.select.SelectTemplateTest
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.103 s -- in jakarta.nosql.tck.select.SelectTemplateTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 112, Failures: 0, Errors: 0, Skipped: 0
```

[tck-test-java-17.txt](https://github.com/user-attachments/files/18747867/tck-test-java-17.txt)


### Additional Specification Requirements

None

### Java Runtime(s)

```
java -version
openjdk version "21.0.5" 2024-10-15 LTS
OpenJDK Runtime Environment Temurin-21.0.5+11 (build 21.0.5+11-LTS)
OpenJDK 64-Bit Server VM Temurin-21.0.5+11 (build 21.0.5+11-LTS, mixed mode, sharing)



openjdk version "17.0.4.1" 2022-08-12
OpenJDK Runtime Environment Temurin-17.0.4.1+1 (build 17.0.4.1+1)
OpenJDK 64-Bit Server VM Temurin-17.0.4.1+1 (build 17.0.4.1+1, mixed mode
```

### Environments

```
❯  uname -a

Darwin Otavios-MacBook-Pro.local 24.3.0 Darwin Kernel Version 24.3.0: Thu Jan  2 20:24:22 PST 2025; root:xnu-11215.81.4~3/RELEASE_ARM64_T6041 arm64
```

### Eclipse Foundation Technology Compatibility Kit License (EFTL)

- [x] By checking this box I acknowledge that the organization I represent accepts the terms of the [EFTL](https://www.eclipse.org/legal/tck.php)

### TCK Requirements and Compatibility

- [x] By checking this box I attest that all TCK requirements have been met, including any compatibility rules.