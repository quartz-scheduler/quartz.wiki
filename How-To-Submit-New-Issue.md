Please note that Quartz is a library, and due to nature of scheduler in general, it's difficult to debug problems with your code. So before you submit a new issue, please do some research on your own first, and prepare the needful information for the developers to help you. Else your issue will likely be close as `invalid`, `need more user info` or simply ignored.

As any open source project, the maintainers are volunteers, so be nice and don't be rude. Ask better and more clear question, and you will likely get a better answers!

Use the following checklist before submitting a new issue:

* See if there is already existing issues already descriptions your problem. Try the closed issues might also help sometimes!

* Try your problem with latest released version of Quartz. It might already have been fixed!

* If you are going to submit an new issue, please provide the following:

  - Clearly describe your problems.

  - Provide Quartz version, properties file used, DB info if there is any, and LOG output at DEBUG level if possible.

  - Provide a standalone test case to reproduce the problem.
 
  - Use dummy Job implementation. We will not able to help you debug your own custom job problems!

  - Do not submit test case with other libraries mixed in. Provide standalone Quartz test case only. We will not able to help you debug other libraries (eg: Spring) that uses Quartz.

* This is Java Quartz Scheduler, not the .NET version! We do not support `.NET/C#` code here.