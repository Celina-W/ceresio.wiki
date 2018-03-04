## Contents
## Navigation
The bulk of your coding is going to be editing the files in the **src** folder, inside your **myApp** folder. The files we're going to be editing in the **src** folder are:
- .\app\app.module (covered in [link]())
- all files in .\pages\about (covered in [link]())
- all files in .\pages\contact (covered in [link]())
- all files in .\pages\home
- all files in .\tabs

## Editing the Tabs
The first thing we're going to do is edit the order of the tabs and rename one of them.
1. In the **src** folder, navigate to *pages\tabs* and open up tabs.ts and tabs.html.
2. In tabs.ts, you'll see this code:
```Typescript
import { Component } from '@angular/core';

import { AboutPage } from '../about/about';
import { ContactPage } from '../contact/contact';
import { HomePage } from '../home/home';

@Component({
  templateUrl: 'tabs.html'
})
export class TabsPage {

  tab1Root = AboutPage;
  tab2Root = HomePage;
  tab3Root = ContactPage;

  constructor() {

  }
}
```

