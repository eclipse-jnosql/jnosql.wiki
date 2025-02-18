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
3ef20d8015a485e8fdb3c7ed93041539abd3ae88dbce9227a0b2acbfbf336197  nosql-1-0-0-tck.zip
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

#### Java 17

```
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.068 s -- in ee.jakarta.tck.nosql.basic.BasicTemplateRecordTest
[INFO] Running ee.jakarta.tck.nosql.basic.BasicTemplateTest
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.050 s -- in ee.jakarta.tck.nosql.basic.BasicTemplateTest
[INFO] Running ee.jakarta.tck.nosql.delete.DeleteFieldConvertTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.060 s -- in ee.jakarta.tck.nosql.delete.DeleteFieldConvertTest
[INFO] Running ee.jakarta.tck.nosql.delete.DeleteRecordTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.085 s -- in ee.jakarta.tck.nosql.delete.DeleteRecordTest
[INFO] Running ee.jakarta.tck.nosql.delete.DeleteTemplateInheritanceTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.114 s -- in ee.jakarta.tck.nosql.delete.DeleteTemplateInheritanceTest
[INFO] Running ee.jakarta.tck.nosql.delete.DeleteTemplateMappedSuperclassTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.067 s -- in ee.jakarta.tck.nosql.delete.DeleteTemplateMappedSuperclassTest
[INFO] Running ee.jakarta.tck.nosql.delete.DeleteTemplateTest
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.090 s -- in ee.jakarta.tck.nosql.delete.DeleteTemplateTest
[INFO] Running ee.jakarta.tck.nosql.select.SelectEnumTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.026 s -- in ee.jakarta.tck.nosql.select.SelectEnumTest
[INFO] Running ee.jakarta.tck.nosql.select.SelectFieldConvertTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.049 s -- in ee.jakarta.tck.nosql.select.SelectFieldConvertTest
[INFO] Running ee.jakarta.tck.nosql.select.SelectMappedSuperclassTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.096 s -- in ee.jakarta.tck.nosql.select.SelectMappedSuperclassTest
[INFO] Running ee.jakarta.tck.nosql.select.SelectNegateTemplateTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.082 s -- in ee.jakarta.tck.nosql.select.SelectNegateTemplateTest
[INFO] Running ee.jakarta.tck.nosql.select.SelectRecordTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.049 s -- in ee.jakarta.tck.nosql.select.SelectRecordTest
[INFO] Running ee.jakarta.tck.nosql.select.SelectTemplateInheritanceTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.090 s -- in ee.jakarta.tck.nosql.select.SelectTemplateInheritanceTest
[INFO] Running ee.jakarta.tck.nosql.select.SelectTemplateTest
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.102 s -- in ee.jakarta.tck.nosql.select.SelectTemplateTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 112, Failures: 0, Errors: 0, Skipped: 0
```

[tck-test-java-17.txt](https://github.com/user-attachments/files/18747867/tck-test-java-17.txt)



#### Java 21

```
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.068 s -- in ee.jakarta.tck.nosql.basic.BasicTemplateRecordTest
[INFO] Running ee.jakarta.tck.nosql.basic.BasicTemplateTest
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.050 s -- in ee.jakarta.tck.nosql.basic.BasicTemplateTest
[INFO] Running ee.jakarta.tck.nosql.delete.DeleteFieldConvertTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.060 s -- in ee.jakarta.tck.nosql.delete.DeleteFieldConvertTest
[INFO] Running ee.jakarta.tck.nosql.delete.DeleteRecordTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.085 s -- in ee.jakarta.tck.nosql.delete.DeleteRecordTest
[INFO] Running ee.jakarta.tck.nosql.delete.DeleteTemplateInheritanceTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.114 s -- in ee.jakarta.tck.nosql.delete.DeleteTemplateInheritanceTest
[INFO] Running ee.jakarta.tck.nosql.delete.DeleteTemplateMappedSuperclassTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.067 s -- in ee.jakarta.tck.nosql.delete.DeleteTemplateMappedSuperclassTest
[INFO] Running ee.jakarta.tck.nosql.delete.DeleteTemplateTest
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.090 s -- in ee.jakarta.tck.nosql.delete.DeleteTemplateTest
[INFO] Running ee.jakarta.tck.nosql.select.SelectEnumTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.026 s -- in ee.jakarta.tck.nosql.select.SelectEnumTest
[INFO] Running ee.jakarta.tck.nosql.select.SelectFieldConvertTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.049 s -- in ee.jakarta.tck.nosql.select.SelectFieldConvertTest
[INFO] Running ee.jakarta.tck.nosql.select.SelectMappedSuperclassTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.096 s -- in ee.jakarta.tck.nosql.select.SelectMappedSuperclassTest
[INFO] Running ee.jakarta.tck.nosql.select.SelectNegateTemplateTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.082 s -- in ee.jakarta.tck.nosql.select.SelectNegateTemplateTest
[INFO] Running ee.jakarta.tck.nosql.select.SelectRecordTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.049 s -- in ee.jakarta.tck.nosql.select.SelectRecordTest
[INFO] Running ee.jakarta.tck.nosql.select.SelectTemplateInheritanceTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.090 s -- in ee.jakarta.tck.nosql.select.SelectTemplateInheritanceTest
[INFO] Running ee.jakarta.tck.nosql.select.SelectTemplateTest
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.102 s -- in ee.jakarta.tck.nosql.select.SelectTemplateTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 112, Failures: 0, Errors: 0, Skipped: 0
```

[tck-test-java-21.txt](https://github.com/user-attachments/files/18747899/tck-test-java-21.txt)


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