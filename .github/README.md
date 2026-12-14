# Pydantic schema dispatch and Expression

This [Commitkin](https://www.commitkin.com) replay shows Pydantic maintainers how a change to schema generation affected [Expression’s existing tests](https://github.com/dbrattli/Expression/pull/333). It is an independent historical demonstration. Neither upstream project sponsors it.

The default branch packages [the parent](https://github.com/pydantic/pydantic/commit/41b1a85dd74a9dfcb1398d3423f2769b213df283). The demo branch applies [Pydantic #13614](https://github.com/pydantic/pydantic/commit/2151025aa51263f3016502b00010b78e4481eaa1), changing only `pydantic/_internal/_generate_schema.py`. Both source trees declare 2.14.0b1. File and built wheel digests distinguish them.

Each snapshot includes the full Python package, license and Hatch metadata inputs. We omitted the rest of the monorepo and removed the uv sources and workspace tables from both manifests to build the standalone wheel. Both use the declared pydantic-core 2.48.0 binary from PyPI. No package version was rewritten.

[Expression replay](https://github.com/commitkin/demo-expression-pydantic)
