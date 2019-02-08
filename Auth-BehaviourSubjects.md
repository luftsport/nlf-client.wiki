## Usage

```
import { NlfAuthSubjectService } from 'app/services/auth/auth-subject.service';


constructor(public authSubject: NlfAuthSubjectService) {}

this.authObservable = this.authSubject.observableAuth;
this.tokenObservable = this.authSubject.observableToken;

```