<div id="template">
      <h1>Installing Cypress from Code</h1>

<h2>Dependencies</h2>

<h3>Git</h3>

<p>You will first need to install the Git version control system on your machine in order to download the Cypress source code packages.  Instructions for installing Git on your system and platform are available <a href="http://git-scm.com/">here</a>.</p>

<h3>Ruby 1.9.2</h3>

<p>Cypress requires the use of the Ruby 1.9.2 or higher programming language.  Instructions for installing Ruby are available <a href="http://www.ruby-lang.org/en/downloads/">here</a>.  For Mac OSX, we recommend using Ruby Version Manager.  Installation instructions for RVM can be found <a href"http://beginrescueend.com/rvm/install/">here</a>.  When installing RVM, be sure that both Git and a C Compiler are installed (XCode) on your system.</p>


<p class="windows_note">
   The best way to install ruby on Windows is by using the RailsInstaller
from <a href="http://railsinstaller.org/">railsinstaller.org</a> which will set up Ruby, Rails, and Git.
</p>

<h3>Bundler</h3>

<p>Once you have installed all the requisite utilities, you will need to install Bundler, the application dependency management tool.  To install Bundler, run the following command:</p>

<p></p><div class="highlight">
<pre>gem install bundler
</pre>
</div>


<h3>MongoDB</h3>

<p>Cypress requires the use of the MongoDB open source document-based database.  To use Cypress, you will need to have installed MongoDB 1.8.* or higher prior to downloading the Cypress code.  Instructions for installing MongoDB are available <a href="http://www.mongodb.org/downloads">here</a>.</p>

<h3>Redis</h3>

<p>Cypress relies on Redis for background jobs via Resque.  To install Redis, please refer to:</p>

<p><a href="http://redis.io/download">http://redis.io/download</a>.</p>

<p>On Mac OSX, a package manager such as <a href="http://mxcl.github.com/homebrew/">Homebrew</a> is an easy way to do the install of Redis.</p>

<p class="windows_note">On Windows, use the 64 bit Windows installer from:
<a href="https://github.com/rgl/redis/downloads">here</a> which also adds Redis Server as a
Windows service (however, you may need to go to the services control
panel to start it manually the first time)
</p>

<p>You can also find information on Redis at the Resque homepage. Resque is used by this project to calculate quality measures in background jobs. We also use resque-status. Please consult the resque-status instructions for working with the resque-web application if you would like to use it to monitor status.</p>

<h3>Installing Cypress</h3>

<p>Once you have installed of the dependency utilities and libraries, you will be able to download and install the Cypress software source code.  At a minimum, there are two core modules which you will need to install to get Cypress up and running.  These are the quality measure definitions and the Cypress web application.  An overview and installation instructions for installing these software modules is detailed below.</p>

<h4>Quality Measure Definitions</h4>

<p>All of the Quality Measure Definitions are located in a separate repository.  To begin the process of downloading and installing Cypress, you should first download the measure definitions from the associated measures repository.</p>

<p></p><div class="highlight">

<pre>git clone git://github.com/pophealth/measures.git
</pre>
</div>


<p>If you intend to make any contributions to the measures project, you will be required to use a fork of the measures Git repository.  To do this, you will need to create an account on GitHub, and create a fork of the measure repository.  Instructions for creating a GitHub account are available <a href="http://help.github.com/">here</a>.  Once you have created a GitHub account, you will be able to create a fork of the measure repository off of the repository website <a href="https://github.com/pophealth/measures">here</a>.</p>

<p>Additionally, you should ensure that all of the latest dependencies for the measures, have been managed and installed by bundler.  To do this, change your file system directory to the new measures repository and issue the following command:</p>

<p></p><div class="highlight">
<pre><span class="nb">cd </span>measures
bundle install
</pre>

</div>

<h4>Cypress Web Application</h4>

<p>Once you have installed the Quality Measure Definitions, you will need to install the Cypress application to run tests and view your results.  Download the web application source code from the cypress repository.</p>

<p></p><div class="highlight">
<pre>git clone git://github.com/projectcypress/cypress.git
</pre>

<p></p><div class="highlight">
<pre><span class="nb">cd </span>cypress
bundle install

</pre>

</div>

If you intend on making any contributions to the Cypress project, you will be required to use a fork of the cypress Git repository.  To do this, you will need to create an account on GitHub, and create a fork of the cypress repository off of the repository website <a href="https://github.com/projectcypress/cypress">here</a>.

<h1>Testing and Startup</h1>

<h2>MongoDB</h2>

<p>You will need to ensure that your MongoDB database is running on your system.  To startup the MongoDB daemon, assuming you have setup your PATH environment variable correctly to include the MongoDB bin directory, you should be able to run the following command:</p>

<p></p><div class="highlight">
<pre>mongod
</pre>
</div>

<p class="windows_note">On Windows, this step is not necessary if you install mongo as a service, which is recommended.  To do so, follow the instructions <a href="http://www.mongodb.org/display/DOCS/Windows+Service">here</a>.<br/>
	<b>NB</b>: you must specify the full path to the mongod.exe file
	(i.e. C:\mongodb\bin\mongod --service); otherwise, the service
	won't work because Windows will look for it in the
	Windows\System32 folder.

</p>

<p>To verify that your instance of MongoDB is working, you should be able to open up another console, and type in the following command:</p>

<p></p><div class="highlight">
<pre>mongo
</pre>
</div>

Which should return the following result:

<p></p><div class="highlight">
<pre>MongoDB shell version: &lt;version &gt;= 1.8.1&gt;
connecting to: <span class="nb">test</span>
&gt; 
</pre>
</div>

<p>If you are using Cypress in an operational setting with live patient records, we strongly advise users to change the user name and password credentials on your MongoDB server, to prevent accidental or malicious use of the patient data in your instance of Cypress.  Instructions for configuring stronger security relating to user name and password credentials are available via the MongoDB <a href="http://www.mongodb.org/">website</a>.</p>

<h2>Redis</h2>

<p></p><div class="highlight">
<pre>redis-server
</pre>
</div>
<p class="windows_note">This step is not necessary on Windows since redis is running as a service.<br/></p>

<a name="resque"></a>
<h2>Resque Workers</h2>

<p>Cypress will kick off background jobs with Resque. For these jobs to actually get performed, you need to be running resque workers. This can be done with the following run from the cypress directory:
</p><div class="highlight">
<pre><span class="nb">cd </span>cypress
bundle <span class="nb">exec </span>rake resque:work <span class="nv">QUEUE</span><span class="o">=</span>* 
</pre>
</div>


<h2>Test Quality Measure Patient Records</h2>

<p>On the measures repository, there are several utilities to allow for testing the Cypress software, and for generating randomized test patient records to ensure that the database, web application, and measure definitions are properly working.  To perform this test, issue the following commands:</p>

<p></p><div class="highlight">
<pre><span class="nb">cd </span>measures
bundle update
<span class="nb">export </span><span class="nv">DB_NAME</span><span class="o">=</span>cypress_development
bundle <span class="nb">exec </span>rake mongo:reload_bundle
</pre>
<p class="windows_note">On Windows, use either set DB_NAME=cypress_development or the System control panel to set an environment variable instead of the "export" above.<br/>
</div>
<p>To verify that the measures have been inserted into mongo, execute the following and confirm that there are 78 measures
<pre>mongo cypress_development
> db.measures.count()
</pre>

<p>Now, change to the cypress directory and run the following rake task to load patient records into mongoDB:</p>
<pre>cd cypress
bundle exec rake mpl:initialize
</pre>
This task will populate the mongo database with the 225 patients from the Test Deck and run an initial quality
measure calculation on them.

<p>To verify that the patient records have loaded successfully, execute the following and confirm that there are 225 records:
<pre>mongo cypress_development
db.records.count()
</pre>

<a name="webserver"></a>
<h2>Test Web Application</h2>

<p>Once you have updated your MongoDB database with quality measures and test data, you will need to startup Cypress:</p>

<p></p><div class="highlight">
<pre><span class="nb">cd </span>cypress
bundle <span class="nb">exec </span>rails server
</pre>

<p>Then you can point a browser at http://localhost:3000 to use the application.</p>

</div>
<a name="update"></a>
<div id="template">
   <h1>Updating an existing Cypress instance</h1>
<p>To get the latest source code, change to the directory that houses your current code base and do a git pull:</p>
<pre>cd cypress
git pull
bundle update
</pre>
<p> and then you can clear out old vendors/products/tests by executing the mpl:initialize rake task:</p>
<pre>bundle exec rake mpl:initialize
</pre>
<p>It is also a good idea to make sure that your quality measures are current by running the reload_bundle rake task
from the measures directory:</p>
<pre>cd measures
git pull
bundle update
bundle exec rake:mongo:reload_bundle
</pre>

<p>Once these steps have been taken, you can restart the <a href="#resque">resque workers</a> and the <a href="#webserver">web server</a> as described above.</p>

<h2>Patient records</h2>
<p>If you have been using the patient records from the zip files in our 
<a href="https://github.com/projectcypress/cypress/downloads">downloads section</a>, please be sure to grab
the latest version of the ones you're previously used.  Occasionally, changes to the software necessitate re-exporting 
the Test Deck.  If you attempt to use the latest Cypress software with outdated patient records it probably won't work.
</p>
</div>
<div id="template">
   <h1>Installing Cypress on Windows</h1>
<p>If you need to install the cypress application on Windows 7, there is a Windows installer avalailble in the 
<a href="https://github.com/projectcypress/cypress/downloads">downloads section</a> of this site. 

</div>