Moonshine tries to provide a good default for your Apache virtual host. You can [see everything it does in the template](https://github.com/railsmachine/moonshine/blob/master/lib/moonshine/manifest/rails/templates/passenger.vhost.erb). This should be enough for most cases, but you may need to customize it further. Rewrite rules, redirects, whatever. Fortunately, [moonshine has an option for that: `configuration[:passenger][:vhost_extra]`](https://github.com/railsmachine/moonshine/blob/a7441965af04a60261549840d6f2fced4f22d95e/lib/moonshine/manifest/rails/templates/passenger.vhost.erb#L214). Anything you configure for that will be included in the virtual host.

There's two ways to add this to your configuration:

* Using YAML in config/moonshine.yml (or config/moonshine/STAGE.yml) 
* Using Ruby in app/manifests/application_manifest.

Here's an example using YAML. It uses the `|` to have a multi-line string with newlines preserved.

<pre>:passenger:
  # other passenger settings go here
  :vhost_extra: |
    AddType application/x-mpegURL .m3u8
    AddType video/MP2T .ts</pre>

For more complex examples, you may want to put this into a template, so you can dynamically generate the extra configuration. Here's an example where we store the extra configuration in a template, then configure moonshine to use it. In `app/manifest/application_manifest.rb`:

<pre>class ApplicationManifest &lt; BaseManifest

 configure :passenger => { :vhost_extra => template('app/manifests/templates/vhost_extras.erb') }

 recipe :default_stack
 # rest of your manifest
end</pre>

Anything in app/manifests/templates/vhost_extras.erb will now be rendered as a template into `/etc/apache2/sites-enabled/APP`.