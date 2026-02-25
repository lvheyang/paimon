# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Apache Paimon is a lake format that enables building a Realtime Lakehouse Architecture with Flink and Spark for both streaming and batch operations. It combines lake format with LSM (Log-Structured Merge-tree) structure, bringing realtime streaming updates into the lake architecture.

## Build Commands

```bash
# Build entire project
mvn clean install -DskipTests

# Format code (Java and Scala)
mvn spotless:apply

# IDE setup: Mark paimon-common/target/generated-sources/antlr4 as Sources Root
```

## Testing

Run the narrowest tests possible:

```bash
# Single method
mvn -pl <module> -Dtest=TestClassName#methodName test

# Single class
mvn -pl <module> -Dtest=TestClassName test
```

## Local Iteration Speedup

Use skip options for faster local iteration (don't rely on these for final verification):

```bash
mvn -pl <module> -Dcheckstyle.skip -Dspotless.check.skip -Denforcer.skip -Dtest=TestClassName#methodName test
```

If your target module depends on other modules, use `-am` to rebuild dependencies together:

```bash
mvn -pl <module> -am -DfailIfIfNoTests=false -Dtest=TestClassName#methodName test
```

## Architecture

The project follows a modular structure:

- **paimon-core**: Core lake functionality - file stores, tables, operations, manifest, index, compaction
- **paimon-common**: Shared utilities, data types, memory management, I/O
- **paimon-flink**: Flink integration with version-specific modules (1.16, 1.17, 1.18, 1.19, 1.20, 2.0, 2.1, 2.2)
- **paimon-spark**: Spark integration (3.2, 3.3, 3.4, 3.5, 4.0)
- **paimon-hive**: Hive connector
- **paimon-format**: Data format support (Parquet, ORC, Avro)
- **paimon-filesystems**: Various filesystem implementations (S3, OSS, Azure, GCS, HDFS, etc.)
- **paimon-api**: Public API definitions
- **paimon-codegen**: Code generation utilities
- **paimon-lucene**: Lucene index support
- **paimon-lance**: Lance index support

## Key Concepts

- **FileStore**: Core abstraction for reading/writing data files
- **AbstractFileStore**: Base implementation with manifest, index, and file management
- **PrimaryKeyFileStoreTable**: Tables with primary keys (supports updates/deletes)
- **AppendOnlyFileStoreTable**: Append-only tables (no updates/deletes)
- **KeyValue**: Core data structure representing records with key-value pairs
- **Manifest**: Metadata about data files
- **Snapshot**: Point-in-time state of the table
- **Tag**: Named snapshot for time travel

## Development Notes

- Based on JDK 8 and Scala 2.12 - higher version syntax features must not be used
- Target Java version: 1.8
- Uses Antlr4 for SQL parsing
- Code follows Flink Java Code Style Guide
