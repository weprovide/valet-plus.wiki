The latest version of Elasticsearch served by Brew can be installed using the command below. By time of writing this is 6.8.

```
valet elasticsearch install
```

To uninstall your current 2.4 version use:

```
brew uninstall elasticsearch@2.4
```


Elasticsearch will run on the default port `9200`, and is accessible at [http://elasticsearch.test/](http://elasticsearch.test/).


### Switching Elasticsearch version

Elasticsearch 6.8 is installed by default with the command above. You can alternatively install other versions with the switch command.
If you're running Magento 2.1 or lower make sure to install Elasticsearch 2.4, since [Magento 2.1 does not support Elasticsearch 5](http://devdocs.magento.com/guides/v2.1/config-guide/elasticsearch/es-overview.html).

Switch Elasticsearch version using one of these commands:

```
valet use elasticsearch|es 2.4
```
```
valet use elasticsearch|es 5.6
```
```
valet use elasticsearch|es 6.8
```