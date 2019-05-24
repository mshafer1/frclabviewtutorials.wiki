# Requirements

Install Jekyll using Ruby for Windows

[Official Documentation](https://jekyllrb.com/docs/installation/windows/)

* ## Install Ruby for Windows
  * Install Ruby 6.4 or newer [Link](https://rubyinstaller.org/)
  * Update Ruby Gems `gem update`
  
* ## Install Jekyll
  * Use Ruby Gem installer: `gem install jekyll bundler`
  * Check that it worked `jekyll -v`

# Build
* `CD {project dir}`
* `jekyll build`

# Previewing

You may need to configure a local web server to view the output.
* One option (if on Windows) is to enable IIS and point a site at the output directory [HTG Documentation](https://www.howtogeek.com/112455/how-to-install-iis-8-on-windows-8/)


# Checking Output
Output is generated under _site folder - open _site/index.html to preview