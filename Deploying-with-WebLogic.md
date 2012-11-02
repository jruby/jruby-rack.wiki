[Oracle WebLogic Server](http://www.oracle.com/technetwork/middleware/weblogic/overview/index.html) 11g (and possibly other newer as well as older versions) require a bit of tuning to deploy JRuby-Rack applications.

We'll set the required configuration in WebLogic's proprietary [deployment descriptor](http://docs.oracle.com/cd/E13222_01/wls/docs90/webapp/weblogic_xml.html) **weblogic.xml** :

```xml
<weblogic-web-app xmlns="http://www.bea.com/ns/weblogic/weblogic-web-app">
  <container-descriptor>
    <prefer-web-inf-classes>true</prefer-web-inf-classes>
    <show-archived-real-path-enabled>true</show-archived-real-path-enabled>
  </container-descriptor>
</weblogic-web-app>
```

If you're using [Warbler](http://github/com/jruby/warbler/) to package up your application into a .war create *config/weblogic.xml* and copy the above content into it. Than update *config/warble.rb* to include this file into the archive's *WEB-INF* directory :

```ruby
Warbler::Config.new do |config|
  # ...

  # Files for WEB-INF directory (next to web.xml). This contains
  # web.xml by default. If there is an .erb-File it will be processed
  # with webxml-config. You may want to exclude this file via
  # config.excludes.
  config.webinf_files += FileList["config/weblogic.xml"]

  # ...
end
```

### Explanation

* **prefer-web-inf-classes** makes sure your application java classes (e.g. packaged in .jar files) are preferred over the server classes. This avoids class collisions e.g. if JRuby uses the same library as the container but with a different version (they both use JodaTime - without this your deployment might end up with exceptions such as a "missing withYear method on org.joda.time.DateTime").

* **show-archived-real-path-enabled** enables the use of `ServletContext.getRealPath` method to map packaged files into FS paths, this is not strictly required as JRuby-Rack has some workarounds but should not hurt.