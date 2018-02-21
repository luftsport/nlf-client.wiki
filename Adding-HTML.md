Adding HTML requires `DomSanitizer` or using the `safe` pipe.

DomSanitizer:
```
// TS
import { DomSanitizer } from '@angular/platform-browser';
export class { 
   image: string;
   constructor(public domSanitizer: DomSanitizer) { }
   
   public setImage() {
     api.getImage(id).subscribe(
        data =>
           this.image = 'data:' + data.content_type + ';base64,' + data.file;
        ....
}

// html:
<img [src]="domSanitizer.bypassSecurityTrustUrl(image)">
```

Safe pipe:
```
 <p [innerHTML]="htmltext | newlines | safe: 'html'"></p>
```