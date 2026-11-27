# jakarta-persistence-applied-data-parent

The parent POM of the `*-jakarta-data` and `*-spring-data` projects of *Jakarta Persistence Applied*.

```
io.github.jinahya:jinahya-parent
└── io.github.jinahya:jakarta-persistence-applied-data-parent
    ├── db2-sample-database-jakarta-data       on the Jakarta EE BOM
    ├── db2-sample-database-spring-data        on Spring Boot
    ├── heads-of-governments-jakarta-data      on Quarkus
    ├── heads-of-governments-spring-data       on Spring Boot
    ├── mysql-sakila-jakarta-data              on the Jakarta EE BOM
    ├── mysql-sakila-spring-data               on Spring Boot
    ├── oracle-sample-schemas-jakarta-data     on the Jakarta EE BOM
    ├── oracle-sample-schemas-spring-data      on Spring Boot
    ├── postgresql-demodb-jakarta-data         on the Jakarta EE BOM
    ├── postgresql-demodb-spring-data          on Spring Boot
    ├── sqlserver-samples-jakarta-data         on the Jakarta EE BOM
    └── sqlserver-samples-spring-data          on Spring Boot
```

The `*-persistence` projects have a parent of their own, `jakarta-persistence-applied-parent`.

## Why a parent of their own

Each project is on a platform, Spring Boot, Quarkus or the Jakarta EE BOM, and takes every version its platform
manages. A version a parent manages wins over the platform's, since an imported bill of materials only fills what is
not managed yet; so this parent imports no platform, and manages only what no platform does.

## What it holds

- **Properties:** the version of each platform, which a project imports itself
  (`${version.org.springframework.boot}`, `${version.io.quarkus.platform}`, `${version.jakarta.jakartaee-bom}`, ...),
  and the versions of the libraries and the JDBC drivers, which a project on the Jakarta EE BOM manages with them; the
  compiler's `target`, `release` and `parameters`.
- **`dependencyManagement`:** `jinahyaee-bom-11` (the `jinahya-persistence-*-11` artifacts),
  `jinahya-object-randomizer` and Podam, which no platform manages.
- **`pluginManagement`:** the compiler, surefire and failsafe versions.
- **`build/plugins`:** the enforcer rules every project has: Java 25 and existing profile ids.

A project keeps the compiler's `source` (17 or 25), its platform's import, its own rules (dependency convergence) and
the configuration of the plugins it runs.

The versions follow `PROJECTS_VERSIONS.asciidoc` of the book's repository; change them there and here together.

## License

[Apache License 2.0](LICENSE)
