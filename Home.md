# Protractor Sandbox wiki

### Helper notes - http server
A quick way of running up an http server for testing how your Protractor/Selenium code plays with html/angular is:
<pre>
npm install http-server -g
http-server
</pre>
The http server takes its home directory to be the one from where you invoked it. So given this...

![](https://github.com/aadennis/ProtractorSandbox/blob/master/assets/images/DirListing01.jpg)

... both index.html and stuff.html will be found by a local browser:

![](https://github.com/aadennis/ProtractorSandbox/blob/master/assets/images/indexHtmlSearch01.jpg)
***
![](https://github.com/aadennis/ProtractorSandbox/blob/master/assets/images/indexHtmlSearch02.jpg)
