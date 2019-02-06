## Using the xhr cache
Configure (optional) `options` then pass it to `apiCache.get`
```
import { ApiCacheService } from 'app/api/api-cache.service';

...

const options: ApiOptionsInterface = {
        query: { projection: { fullname: 1 } }
      };
const data$ = this.apiCache.get(['unique-key', this.id, options.query], this.Service.getSomething(this.id, options));
```
then subscribe as normal
```
data$.subscribe(
          data => {}
          err => {},
          () => {}
        );
```