SCD4J stands for Simple Continuous Delivery for Java and Groovy Developer.

In short, SCD4J is an automation platform for configuring and installing your Web IT infrastructure. With just one command you can install clusters and deploy applications. That is important to say that SCD4J is not another option for [Puppet](http://puppetlabs.com/) or [Chef](https://www.chef.io/). It is, actually, a **SIMPLER** option than those tools. 

Advantages of using SCD4J

* Very specific purpose
    * In opposite to Puppet and Chef, SCD4J was designed with a very specific purpose: small and medium enterprises which opt to use Java technologies.
* Very tiny learning curve for Java or Groovy Developers
    * SCD4J : uses groovy (don't know groovy, use Java)
    * Puppet: uses a very specific DSL or ruby
    * Chef  : uses a subset of ruby
* Uses very well know solutions
    * For configuring: gradle
    * For coding: groovy
    * For templating: groovy templates, apache velocity, mustache or handlebars
    * For binary repositories: Maven, Ivy, url and local files
* Use your tools that you already known and love
    * Use your Artifactory or Nexus to deploy your packages
    * You can use own your development environment
* Sys admins closer to developers
    * Developers can easily jump into infra-structure code because SCD4J uses a very familiar language and environment
* No environment configuration required
    * No need to install a coordinator server and to perform complex configuration on it
* Very simple IT Configuration Structure
    * SCD4J : uses Module and File Hooks where you can use many provided helper functions
    * Puppet: uses a DSL similar to JSON, but with conditional operators and object-oriented class structure.
    * Chef  : uses recipes, knife, etc. WTF?!?!

It is important to say that if you already use Puppet or Chef and you are happy with that, keep use them.  Both of them are amazing tools. On the other hand, if you think they are too generic and you are used to work in web systems in Java or Groovy, give SCD4J a try.