## NlfConfig
### Imports
```
import {Component, ..., Inject } from '@angular/core';
import { NlfConfig, NLF_CONFIG } from 'app/nlf-config.module';
```

### Constructor
```
constructor( @Inject(NLF_CONFIG) private config: NlfConfig) {}
```

## Environment
```
import { environment } from 'environments/environment';
...
// Make public
public ENV = environment;
```