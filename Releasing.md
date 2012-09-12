For contributors, the **jruby-rack** release process goes something like the following:

1. Ensure that release version is correct in _pom.xml_ and `mvn install`
   runs clean.
2. Ensure generated changes to _src/main/ruby/jruby/rack/version.rb_ are
   checked in.
3. Ensure _History.txt_ is updated with latest release information.
3. Tag current release in git: `git tag <version>`.
4. Push commits and tag: `git push origin master --tags`
5. Build gem: `rake clean gem`
6. Push gem: `gem push target/jruby-rack-*.gem`
7. Release jar to maven repository: `mvn -DupdateReleaseInfo=true deploy`
8. Bump the version in _pom.xml_ to next *X.X.X.dev-SNAPSHOT* version, 
   (run `mvn install`) and commit the changes.