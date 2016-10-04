* Clone this repo `git clone https://github.com/timdownsisarealboy/beanstalk-dropwizard-swagger-example`
* Install Java 8
 * On [Windowns](https://docs.oracle.com/javase/8/docs/technotes/guides/install/windows_jdk_install.html)
 * On OSX `brew cask install java`
* Install Maven
 * On [Windows](https://maven.apache.org/install.html)
 * On OSX `brew install maven`
* Make sure you're in the the `beanstalk-dropwizard-swagger-example` directory and run `mvn package`
* Install elastic beanstalk CLI 
 * [Windows](http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-install-windows.html)
 * [OSX](http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-install-osx.html)
* Make sure you're in the the `beanstalk-dropwizard-swagger-example` directory and run `eb init`
 * Use provided credentials
 * Choose #1 (My First Elastic Beanstalk Application)
* Run `eb local run`
* Visit http://localhost:8080/hello-world