Every SCD4J project has the following structure:

<pre><code>build.gradle
modules/
       example-module1/..
       example-module2/..
config/
       example-development.conf
       example-testing.conf
       example-staging.conf
       example-production.conf</code></pre>

The file `build.gradle` is where you must configure your project. For example:

<pre><code>plugins {
  id "com.datamaio.scd4j" version "PUT_HERE_THE_LATEST_SCD4J_VERSION"
}

scd4j {
	install {
		modules "example-module1", "example-module2"
		config "example-staging.conf"		
	}
}</code></pre>

The `modules` configuration represents the modules you want to install. Each provided entry must be a directory inside of `modules/` folder. 

The `config` configuration must contains the properties file that you would like to use during the installation (the provided file must exists in the directory `config/`). These properties files are used mainly to differentiate environments. For example, the `user name` and `passwords` of a database will be different from staging to production. In order to ensure the correct installation in each development stage you will need to have one config file for each environment.



Download [scd4j-examples](https://github.com/scd4j/gradle-plugins/tree/master/scd4j-examples) and execute the following examples:

### FirstSteps



### UsingMustacheTemplateEngine