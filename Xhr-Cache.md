## Using the xhr cache
Configure (optional) `options` then wrap the `GET` in `apiCache.get`
```
import { ApiCacheService } from 'app/api/api-cache.service';

...

const options: ApiOptionsInterface = {
        query: { projection: { fullname: 1 } }
      };

this.apiCache.get(
             ['unique-key', this.id, options.query],
             this.Service.getSomething(this.id, options)
             ).subscribe(
                data => {}
                err => {},
                () => {}
             );
```