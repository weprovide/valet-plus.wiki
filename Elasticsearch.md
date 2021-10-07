The latest version of Elasticsearch served by Brew can be installed using the command below. By time of writing this is 7.

```
valet elasticsearch install
```


Elasticsearch will run on the default port `9200`, and is accessible at [http://elasticsearch.test/](http://elasticsearch.test/). You can check your Elasticsearch running state and version with:
```
curl localhost:9200
```


### Switching Elasticsearch version

Elasticsearch 7 is installed by default with the command above. You can alternatively install other versions with the switch command.
Check your Magento version and the supported Elasticsearch versions at http://devdocs.magento.com/guides/v2.1/config-guide/elasticsearch/es-overview.html.

Switch Elasticsearch version using one of these commands:

```
valet use elasticsearch|es 6
```
```
valet use elasticsearch|es 7
```