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


Also as <a href="http://groups.drupal.org/user/1318074"> defiantbyte  </a> points out:
Along with the User variable you need to also comment out the _DOMAIN variable or else it will point the o1 domain at the o2 aegir instance.
<hr>
<strong> UPDATE: </strong><br>
As suggested by <a href="http://groups.drupal.org/user/1318074"> defiantbyte, </a> the octopus.cnf file will now be created per Octopus instance, which in return solves the issue of needing to comment out the _USER and _DOMAIN variables.
Related issue: http://drupal.org/node/1366564