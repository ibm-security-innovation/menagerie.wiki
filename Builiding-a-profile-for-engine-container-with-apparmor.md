<h1>Builiding a profile for engine container with apparmor </h1>

1. Install apparmor utilities by <code>apt-get install appramor-utils</code>
2. Create a file containing an an empty profile for your engine in /etc/apparmor.d in complain mode:
    <pre><code>#include &lt;tunables/global>
    
    profile menagerie_myengine flags=(attach_disconnected,mediate_deleted,complain) {
      #include &lt;abstractions/menagerie.container> 
      #this should be included only for the basic container/engine profile ( if nested - remove it)
    }

    #flags =(attach_disconnected,mediate_deleted must be there for docker containers
    </code></pre>
3. Load new profile to apparmor - run <code>/etc/init.d/apparmor reload</code>  
   If there are any syntax issues you will see it while reloading.
4. Check your profile is loaded in complain mode properly - run <code>/etc/init.d/apparmor status</code>
5. Edit engines.json to include run_flags: '--security-opt apparmor:menagerie_myengine'
6. Run <code>tail -f /var/log/kern.log</code> or <code>tail -f /var/log/syslog</code>
7. Activate your container via the menagerie api <code>curl 127.0.0.1:80/myengine/upload --data-binary @/path/to/file</code>
8. Watch the tail to see any apparmor audit messages
9. Run <code>aa-logprof</code> accept all needed and save 
10. If there was nothing to save and no audit messages - You are done for complain mode - go to step 15.
11. Run <code>aa-logprof -m MARK</code> to mark current position as the last position profiling was done.
12. You can check for the changes in your profile file under /etc/apparmor.d .
13. Examine the audit messages from 'syslog' relating to your profile - Look for apparmor messages for your profile with <code>operation="exec"...target="apktool_run_sh//null-##"</code> and then <code>profile=menagerie_myengine//null-##</code> - these indeicate a child process - the <code>comm=</code> notes the sub process name.<pre><code>Feb 22 07:27:07 vagrant-ubuntu-trusty-64 kernel: [497350.380525] type=1400 audit(1456126027.494:59068): apparmor="ALLOWED" operation="exec" profile="apktool_run_sh" pid=6744 comm="run.sh" requested_mask="x" denied_mask="x" fsuid=0 ouid=0 target="apktool_run_sh//null-84"
Feb 22 07:27:07 vagrant-ubuntu-trusty-64 kernel: [497350.380525] type=1400 audit(1456126027.494:59069): apparmor="ALLOWED" operation="open" profile="apktool_run_sh//null-84" name="/etc/ld.so.cache" pid=6744 comm="apktool" requested_mask="r" denied_mask="r" fsuid=0 ouid=0
Feb 22 07:27:07 vagrant-ubuntu-trusty-64 kernel: [497350.380525] type=1400 audit(1456126027.494:59070): apparmor="ALLOWED" operation="getattr" profile="apktool_run_sh//null-84" name="/etc/ld.so.cache" pid=6744 comm="apktool" requested_mask="r" denied_mask="r" fsuid=0 ouid=0</code></pre>
You need to explicitly state (in the profile file) which apparmor profile will apply to the child process.
You have a few choices of how to guard the child process.
	- use the same profile.
	- define a child profile for it.
	- define a new apparmor profile for it.
	- run unconfined.
<p>Actions:
	* Same profile  - add line in your profile <pre> /path/to/file ix,</pre>
	* Child profile - define an new empty profile nested in the current as in step 2 above. ( only one nesting is possible) <pre>profile /path/to/file ...</pre> or <pre>profile child_profile_name ...</pre> and add line <pre>/path/to/file cx,</pre> or <pre>/path/to/file cx -> child_profile_name,</pre>
	* Independant Profile - define an empty profile as above new_profile_name in complain mode - it is recommended  to define it in the same file next to the current profile or in a separate file. add line <pre>/path/to/file px -> new_profile_name,</pre>
	* Unconfined - add line in your profile <pre>/path/to/file ux,</pre>
14. Go to step 3. # As you approve things apparmor will reveal more details - it will take a few steps  to complete full profile
15. When all cycles are finished - no more audit messages appear for your application. you can move it to enfore mode. use aa-enforce with profile file name - it will move all complain mode profile to enforce in the file.
16. Run step 7 and see test has preformed as expected.

