## ngx-easy-table

### Component
```
import { Columns, Config, DefaultConfig, STYLE } from 'ngx-easy-table';

tableConf: Config;
public columns: Columns[] = [
    { key: 'value', title: 'Value Title' },
];

ngOnInit() {

    this.tableConf = DefaultConfig;
    this.tableConf.tableLayout.style = STYLE.TINY;
    this.tableConf.headerEnabled = false;
}
```

### Template
```
<ngx-table [configuration]="tableConf" [data]="functions" [columns]="columns">
  <ng-template let-row let-index="index">
      <td>
        ...
      </td>
  </ng-template>
</ngx-table>
```

    <ng-template let-row let-index="index">
