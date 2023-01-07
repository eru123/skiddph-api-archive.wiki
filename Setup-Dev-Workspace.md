### Requirements
Before going to next steps make sure that the following software are installed on your system
 - [XAMMP](https://www.apachefriends.org/download.html) or [Laragon](https://laragon.org/download/index.html)
   - You must run the following services: `apache2`, `php`, and `mysql`
 - [Composer](https://getcomposer.org/download/) installed globally

### Clone repository
```bash
git clone https://github.com/eru123/api
```

### Switch to your dev branch with VSCode
Click branch selector and select your dev branch

![image](https://user-images.githubusercontent.com/39824083/211147619-decae18c-43af-480d-8a79-6c7a4c89eac6.png)
![image](https://user-images.githubusercontent.com/39824083/211147899-d0bf0e0a-4fdd-4d20-828a-4cd5947aef7f.png)


### Switch to your dev branch using git-cli
```bash
git checkout jericho
git branch
```

![image](https://user-images.githubusercontent.com/39824083/211147971-f5a8b495-0955-431f-bd81-35fd869e9ff3.png)

### Install composer dependencies
```bash
composer install -o
```

### Composer Dump
If you have created another Class that is included in the composer autoload make sure to dump autoload to take effect of your changes.
```bash
composer dumpautoload -o
```

### Done
Congrats you are now good to go on your dev journey!


