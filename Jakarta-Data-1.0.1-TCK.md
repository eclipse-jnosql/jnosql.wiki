https://github.com/jakartaee/data/issues/942

## Organization
Eclipse Foundation

## Implementation

Eclipse JNoSQL 1.1.4: https://github.com/eclipse-jnosql/jnosql/releases/tag/1.1.4

## Specification
Jakarta Data 1.0.1

## Technology Compatibility Kit (TCK)

Jakarta Data 1.0.1 TCK https://download.eclipse.org/ee4j/data/jakartaee11/staged/eftl/

## Technology Compatibility Kit (TCK) Validation

```
❯ shasum -a256 data-tck-1.0.1.zip
92babb604b4e346f8d19929979c1d6aaf013fdf990b5e97bdd95502ad7db5b4c  data-tck-1.0.1.zip
```

## Technology Compatibility Kit (TCK) Results

```
[INFO] Tests run: 73, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.988 s - in org.eclipse.jnosql.tck.MyEntityTests
[INFO]
[INFO] Results:
[INFO]
[INFO] Tests run: 74, Failures: 0, Errors: 0, Skipped: 0

```

[tck-result.txt](https://github.com/user-attachments/files/18674789/tck-result.txt)


## Additional Specification Requirements

**None**

## Java Runtime(s)

```
openjdk version "17.0.4.1" 2022-08-12 OpenJDK Runtime Environment Temurin-17.0.4.1+1 (build 17.0.4.1+1) OpenJDK 64-Bit Server VM Temurin-17.0.4.1+1 (build 17.0.4.1+1, mixed mode
```

```
openjdk version "21.0.1" 2023-10-17 LTS OpenJDK Runtime Environment Temurin-21.0.1+12 (build 21.0.1+12-LTS) OpenJDK 64-Bit Server VM Temurin-21.0.1+12 (build 21.0.1+12-LTS, mixed mode)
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