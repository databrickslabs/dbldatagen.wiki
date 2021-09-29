Welcome to the data-generator wiki!

The Databricks data generator (`dbldatagen`) is available as public preview at present. 

It supports all major functionality and is code complete

## Roadmap for initial release

steps:
- [x] soft release (with docs hosted as GitHub pages)
- [ ] package release (with docs hosted via ReadTheDocs) and data generator available via package

Key features in initial release:
- [x] Data generation with support for generation of data conforming to statistical distributions
- [x] Faker integration via plugin mechanism
- [x] Support for generation of streaming data
- [x] Support for generation of multi-table data with consistency between primary and foreign keys
- [x] Support for generation of CDC style data
- [x] Support for generation of IOT style data


Todo items:
- [x] Additional sections in help content

- [ ] fixup consistency of arg naming for withColumn, withColumnSpec, withColumnSpecs

- [ ] fixup of function names for consistency (will follow PySpark SQL conventions)
  - [X] fixup of public API method names (should be very few remaining) => will adopt camelCase throughout
  - [ ] fixup of private method names => will adopt camelCase thoughout
 
- [X] addition of doc sections on CDC and multi-table data generation
 

## Online Help
- Goto [Github pages](https://github.com/databrickslabs/dbldatagen/deployments/activity_log?environment=github-pages)
- click on `view deployment` link to access latest help

- The following direct link will bring you to the documentation: [ Databricks Data Generator online documentation](https://databrickslabs.github.io/dbldatagen/public_docs/index.html)
