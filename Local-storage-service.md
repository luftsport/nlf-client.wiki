```
import { NlfLocalStorageService } from 'app/services/storage/local-storage.service';
...
constructor(private storage: NlfLocalStorageService) {}
```

Then use it as
* getId()
* getSettings()
* getSetting('default_club')