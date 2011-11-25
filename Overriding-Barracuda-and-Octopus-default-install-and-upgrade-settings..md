Once you have installed your <a href="http://drupal.org/project/barracuda"> Barracuda </a>  master instance and your first <a href="http://drupal.org/project/octopus"> Octopus </a> satellite instance,
you will find two new handy configuration files <strong>.barracuda.cnf</strong> and <strong>.octopus.cnf</strong> have been created in the root users home directory.<br>
Based on the options that you configured in the install scripts first time around,
these configuration options will now come into play any time you run the Barracuda or Octopus scripts.

***

<h2>Default Settings</h2>
The <strong> .barracuda.cnf </strong> contains two parts:
<ul>
 <li> The group of settings that <strong> cannot </strong> and will <strong>not</strong> be overridden.</li>
 <li> The group of settings that <strong> can </strong> and  <strong>will</strong> be overridden.</li>
</ul>
The <strong> .octopus.cnf </strong> contains two parts:
<ul>
 <li>The group of settings that <strong> can </strong> and  <strong> will </strong> be overridden.</li>
 <li>The group of settings that <strong> will be overriden </strong> by config files stored in the /data/disk/o1/log/ directory, <strong> but only on upgrade </strong></li>
</ul>
<strong> Note:</strong><br>
*You will need to edit or comment out the _USER variable in this file when you wish to use the Octopus script to install or upgrade a different satellite instance.*