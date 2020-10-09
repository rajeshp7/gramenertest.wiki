Object Repository should be defined in Object_repo.yaml under artefacts/objects folder. The object repository contains two components, 
1. Screen - Name of the screen. All controls of the screen should be mentioned under this as controls.
2. Control - It is a combination of control name and control property

The control property can be mentioned with its id, xpath, class name, link text, tag name

Id - should start with `#`. eg: `- username: '#user-name'`

Xpath - should start with `//`. eg: `- button: '//span[contains(text(),"LOGIN")]'`

Class Name - should start with `.`. eg: `- view_filter_path: '.view_selectpicker'`

Tag Name - should start with `Tag.`. eg: `- colodr: Tag.fill`

Link text - Should be mentioned as a plain text without any prefix. eg: `- lsgconsum: LSG Consum`

Object_repo.yaml example:

`Login:`

  `- username: '#user-name'`

  `- password: '#password'`

  `- button: '//span[contains(text(),"LOGIN")]'`

`Home:`

  `- hamburgermenu: '//*[@id="pages_button"]/figure/img'`

  `- pnpsbutton: '//*[@id="pages_item"]/li[4]/a'`

  `- pnpstitle: '/html/body/header/div[2]/div/div[1]/div/span'`

