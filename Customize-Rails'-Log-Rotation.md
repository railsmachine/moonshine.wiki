Moonshine provides `logrotate` for your application's log directory automatically. Sometimes you may need to keep them longer, for whatever reason.

Most common is to change the options. Here's an example you can add to your `config/moonshine.yml`:

<pre>:rails_logrotate:
  :options:
    - daily
    - missingok
    - compress
    - delaycompress
    - sharedscripts</pre>

These are actually the defaults. Check out the [man page](http://linuxcommand.org/man_pages/logrotate8.html) for all the logrotate options.