Use these short-codes to link between versions and products.

## Create a link

Link to a page within the same _section_ and version:

```
Visit the [architecture overview][1].

[1]: ../architecture
```

or

```
Visit the [architecture diagran][1].

[1]: ../architecture#architectural-diagram
```

Link to a page within the same _product_ and version:

```
Visit the [installation guide][2].

[2]: ../../installation/overview
```

Link to the latest version of a page within a different product:

```
Visit the [Sensu Enterprise API docs][3].

[3]: /sensu-enterprise/latest/api/
```

Note: `latest` functionality doesn't work locally.

## Broken links

Sensu docs maintainers should check for broken links periodically using http://www.brokenlinkcheck.com.
