
JRuby-Rack is available as a Ruby-friendly [gem](http://rubygems.org/gems/jruby-rack) release as well as a standalone Java-Servlet-friendly [jar](http://repo2.maven.org/maven2/org/jruby/rack/jruby-rack/) released using Maven, look for the latest version by [searching](http://search.maven.org/#search|ga|1|jruby-rack) for *jruby-rack* at http://search.maven.org/ ...

JRuby-Rack gets also bundled when using [Warbler](http://github.com/jruby/warbler), which is available as a Ruby gem (`jruby -S gem install warbler`) on MRI/JRuby.

### Rack

JRuby-Rack is compatible with multiple versions of [Rack](http://rack.rubyforge.org) (1.1 - 1.5). The rack gem is vendored and bundled with our artifacts, but it's rarely used these days. If you use **Bundler** and/or **Warbler** the bundled/packaged version will be used, it's only there as a last resort (for an out of the box **Rack** experience).

### JRuby on Rails

[JRuby on Rails](https://github.com/jruby/jruby/wiki/JRubyOnRails)

[Java Servers](https://github.com/jruby/jruby/wiki/Servers)

[[Rails Step by Step]]

[[Deploying with WebLogic]]

### Understanding the Metal

[JRuby Performance Tunning](https://github.com/jruby/jruby/wiki/PerformanceTuning)

[Concurrency in JRuby](https://github.com/jruby/jruby/wiki/Concurrency-in-jruby)

### JRuby::Rack Stuff

[[Releasing]]
