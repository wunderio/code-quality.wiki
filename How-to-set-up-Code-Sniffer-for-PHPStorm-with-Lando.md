**PS. This setup was written by using PhpStorm 2022.2.3, Lando 3.6.4, Ubuntu 20.04.5 LTS. Give feedback if you got it working with some other setup.**

First install Code Quality tool https://github.com/wunderio/code-quality#installation (minimum version 2.2.1). [2.2.1](https://github.com/wunderio/code-quality/releases/tag/2.2.1) includes a ruleset called **WunderAll** which groups together **WunderDrupal** and **WunderSecurity** rulesets. This is needed because in PHPStorm it’s not possible to choose multiple rules.

Start your Lando project

`lando start`

Take note of the image running Lando PHP image:

`docker ps --format "table {{.Image}}\t{{.Command}}\t{{.Status}}" | grep php`

In our case, it’s: **devwithlando/php:8.1-fpm-4**.

Open PhpStorm.

Set up CLI interpreter. For this go to File → Settings → PHP → Quality Tools → PHP_CodeSniffer. Click on the three dots on the "Configuration" line.

![1](https://user-images.githubusercontent.com/492375/201331226-c6a73aa6-f92a-4cb3-9cb8-8f54e05e9dda.png)

Press + button and then three dots in the "PHP_CodeSniffer By Interpreter" dialog to add a new CLI Interpreter.

![2](https://user-images.githubusercontent.com/492375/201331302-fed6f5af-5711-4651-b99e-f8a631960628.png)

Press + button and then choose "Select From Docker, Vagrant, VM, VSL, Remote…"

![3](https://user-images.githubusercontent.com/492375/201331322-ec0f6428-24ca-4720-b8b2-332323694464.png)

Select Docker from the radio button options and press "New…" on the "Server" line.

![4](https://user-images.githubusercontent.com/492375/201331344-f82d2e1e-449a-4374-8553-e612d645cd51.png)

Default settings should be ok and there should be a message "Connection successful. Press OK.

![5](https://user-images.githubusercontent.com/492375/201331403-0cfd9833-d079-45f5-a3ad-0a50ec854383.png)

Set "Image name" to previously found **devwithlando/php:8.1-fpm-4** and press OK.

![6](https://user-images.githubusercontent.com/492375/201331467-f2ac4e0c-049d-4d29-8020-36350325fba4.png)

Uncheck "Visible only for this project", also you should see your PHP version and config file names loaded from the Lando instance. Press OK.

![7](https://user-images.githubusercontent.com/492375/201331509-acee9cbc-958c-4e0a-8f33-4417dc69ce3c.png)

Now choose the newly created interpreter and press OK.

![8](https://user-images.githubusercontent.com/492375/201331530-b9fecf52-3fcd-46d5-ba99-570aa9037019.png)

Click on the folder icon on the "Docker container" line.

![9](https://user-images.githubusercontent.com/492375/201331552-41fad16e-4b3a-47aa-8199-f516d4c87b52.png)

Click on the pencil icon and in the "Volume binding" dialog change "Container path" to /app. Press OK and OK.

![10](https://user-images.githubusercontent.com/492375/201331569-9e8986ff-93e6-473e-b3b1-d303189c6fec.png)

Change PHP_CodeSniffer path to **/app/vendor/bin/phpcs** and "Path to phpcbf" to **/app/vendor/bin/phpcbf** and press Validate. You should see a message bottom of the window with something like "OK, PHP_CodeSniffer version 3.7.1 (stable) by Squiz". Press Apply and then click on the link "PHP_CodeSniffer inspection".

![11](https://user-images.githubusercontent.com/492375/201331620-94f378ae-19e5-4d1d-9920-54aae498d8f7.png)

Make sure "Check files with extensions" has all the needed extensions. Mine was missing **module**. Then choose WunderAll from the "Coding standard". Press OK in all windows and you should be good to go.

![12](https://user-images.githubusercontent.com/492375/201331630-a279f6ba-002c-4a43-b718-a06537dcbf59.png)

Now you should see PHPStorm underlining problematic code and when hovering there with the mouse, you’ll see more information and it's starting with **phpcs:**. Also if you click on the "PHP Code Beautifier and Fixer: fix the whole file" then it does exactly what it says :)


![13](https://user-images.githubusercontent.com/492375/201331671-ea6fb67f-6219-41d2-90de-1d3cdc8e796c.png)

