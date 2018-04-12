When creating a release, be sure to create a git archive and upload to the release in addition to the archive that github automatically creates. This is necessary for registering with omeka.org. [More information here](https://omeka.org/s/docs/developer/register_an_addon/).

For example, to create a tarball for tagged release v1.1.1:

```
git archive --output=Elasticsearch.zip --prefix=Elasticsearch/ v1.1.1
```