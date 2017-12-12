## REST api definition
### rest.service
This handles all actual http connections (get, post, put, patch)

Note that access tokens are handled by the http interceptor in root

### resource.service
Extends rest.service with custom options for resource

### Usage in components
Use the resource service(s) you need. To fill in the request object `options: OptionsInterface` use something like:
```
let options: OptionsInterface = {
        params: { page: this.pagination.offset,
                  max_results: this.pagination.limit,
                  sort: this.sort
                },
        headers: {'X-Some-Header': 'Have a fishy day!'},
    }
```
The prams property follow the query interface QueryInterface which follows [Eve's](http://python-eve.org) query syntax (similar to raw MongoDB syntax)
```
export interface QueryInterface {
  where?: any; //string mongodb query
  max_results?: number; //number
  page?: number; //number
  sort?: any; //string or array? [{key: 1}] or ["-key", "key2", ...]
  aggregate?: any; //string
  projection?: any; 
}
```

Then call the resource.service:
```
this.resourceService.getListFromResource(options).subscribe(
      data => {
        this.data = data._items; //Eve holds data in the _items property of the response
      },
      err => console.error(err),
      () => console.log("Done")
      );
    }
```