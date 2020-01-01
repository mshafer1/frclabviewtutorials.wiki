# Requirements

Install Jekyll using Ruby for Windows

<a href="https://jekyllrb.com/docs/installation/windows/" target="_blank">Official Documentation</a>

* ## Install Ruby for Windows
  * Install Ruby 6.4 or newer <a href="https://rubyinstaller.org/" target="_blank">
  * Update Ruby Gems `gem update`

* ## Install Bundler and then Jekyll along with other dependencies
  * Use Ruby Gem installer: `gem install bundler`
  * `cd {project dir}`
  * Install Jekyll and other dependencies `bundle install`
  * Check that it worked `bundle exec jekyll -v`

# Build
* `cd {project dir}`
* `bundle exec jekyll build`

# Previewing

You may need to configure a local web server to view the output.
* Easiest option:
  `bundle exec jekyll serve` tells Jekyll to serve up the built site on a local port
* Another option (if on Windows) is to enable IIS and point a site at the output directory <a href="https://www.howtogeek.com/112455/how-to-install-iis-8-on-windows-8/" target="_blank">HTG Documentation</a>
* Another is to use a temporary Python server using Flask module
  * Download <a href="https://techit.mandmshafer.com/Blog/flaskFiles/quick_flask.py" download>quick_flask.py</a>
  * Put it with the Jekyll output (./_site)
  * Run `python3 quick_flask.py`
  * Load localhost:5000 in the browser to preview
  * ... More details at <a href="https://techit.mandmshafer.com/Blog/super_light_weight_static_server.html" target="_blank">Blog Post publishing quick_flask.py</a>



# Checking Output
Output is generated under _site folder - open _site/index.html to preview
