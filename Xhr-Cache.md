## Using the xhr cache
Configure (optional) `options` then wrap the `GET` in `apiCache.get`. Cache is stored locally in users's browsers local storage and will be cleared on logout or closing the window/tab.
```
import { ApiCacheService } from 'app/api/api-cache.service';

constructor(private service: Service,
            private apiCache: ApiCacheService) { }
...

const options: ApiOptionsInterface = {
        query: { projection: { fullname: 1 } }
      };

this.apiCache.get(
             ['unique-key', this.id, options.query],
             this.service.getSomething(this.id, options)
             ).subscribe(
                data => {}
                err => {},
                () => {}
             );
```