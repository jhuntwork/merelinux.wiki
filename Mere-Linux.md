# Core Principles and Goals
_"It's not the daily increase but daily decrease. Hack away at the unessential."_ &mdash; Bruce Lee

That nicely describes one of our core values. Simplicity is a sign of good design and efficiency in purpose. Popular Linux distributions have a hard time keeping things simple these days. Often that's a result of attempting to cover every conceivable use case. Here, Mere Linux aims to provide a small, simple OS layer for the purpose of running a single stable web service or application. Below are some of the technical design patterns which feed and drive a small, simple operating system.

* [Microservices](https://en.wikipedia.org/wiki/Microservices)
* [Continuous Delivery](https://en.wikipedia.org/wiki/Continuous_delivery)
* [Separation of Concerns](https://en.wikipedia.org/wiki/Separation_of_concerns)
* [Pets vs. Cattle](https://blog.engineyard.com/2014/pets-vs-cattle)
* Virtualization and/or Containerization are the primary means of delivering on the above today and so become the presumed environment.

Of course, it is possible to adhere to the above principles using one of the popular Linux distributions, but there are often many challenges. What happens when the OS layer itself is crafted from the beginning to fit these principles?

## Implementing Core Principles
Here are some of the specific design choices, patterned after the above principles that have been made so far. _(Some may be subject to change as Mere Linux matures.)_

* Use [musl libc](http://www.musl-libc.org/) instead of glibc
* Use [pacman](https://www.archlinux.org/pacman/) for package management
* Replace many common Linux packages with [busybox](https://busybox.net/)
* Use [s6](http://skarnet.org/software/s6/) as init and for supervising services
* Build and ship static binaries, where possible
* The kernel can be optimized for virtualization. It therefore can be monolithic and so module support isn't necessary
* Treat the OS as if admins will rarely, if ever, log in to a shell. This has implications, like:
  * man pages or additional documentation are likely not necessary to be packaged and shipped
  * A full featured shell like bash or zsh is not required (pacman build utilities currently require bash, but most run-time use cases will not)
  * i18n in the OS itself is low priority
  * it should go without saying that any type of X11 support is unnecessary
