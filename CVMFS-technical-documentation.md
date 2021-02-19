== Introduction ==
This page describes commands and tasks for administration of [[CVMFS]].

== CVMFS Client ==
=== Debugging ===
* See the [https://cvmfs.readthedocs.io/en/stable/cpt-quickstart.html#troubleshooting debugging guide].
* To see debug information you can set <code>CVMFS_DEBUGLOG=/tmp/cvmfs.log</code> for a short time (it produces large log volumes).
** You will need to do a reload to enable or disable this configuration setting. 
** Important: make sure the CVMFS user can write to this file, wherever it is, as well as <code>${CVMFS_DEBUGLOG}.cachemgr</code> .
* <code>cvmfs_config bugreport</code> # capture a tarball report to send to CVMFS developers for debugging.

=== General utilities ===
This is an ''incomplete'' list of useful commands. For more details see the [http://cvmfs.readthedocs.io/en/stable/cpt-configure.html#auxiliary-tools documentation].
==== cvmfs_config ====
Some of these commands are informational and can be run without root privilege.
* <code>cvmfs_config [-j4] fsck</code> # check data files and catalog in cache (using 4 threads)
* <code>cvmfs_config showconfig</code> # show configuration
* <code>cvmfs_config chksetup</code> # validate the configuration. Checks for syntax errors, tests network connections for all proxy/server permutations, etc.
* <code>cvmfs_config probe</code> # check and ensure that repos are mounted. Basically like doing <tt>ls</tt> in each repo
* <code>cvmfs_config status</code> # show mounted repos and pids
* <code>cvmfs_config stat -v</code> # show usage information (error counters, etc.) 
* <code>cvmfs_config wipecache</code> # clear the CVMFS cache. Useful for testing to ensure that new content is being retrieved from the server instead of from cache.
* <code>cvmfs_config umount</code> # try to unmount repositories (if there are open file descriptors it will fail and show them)
* <code>cvmfs_config [-c] reload</code> # apply configuration changes

==== cvmfs_talk ====
These commands provide more lower-level control and require root privilege. Some of this functionality is provided in a more convenient or high-level way by the <code>cvmfs_config</code> utility.
The <code>cvmfs_talk</code> utility interacts with running CVMFS processes (i.e. active repositories) individually, so you may need to first run <code>cvmfs_config probe</code> in order to start the processes. You can interact with all repositories, or a particular one specified with <code>-i</code>.
* <code>cvmfs_talk</code> # show help info
* <code>cvmfs_talk hotpatch history</code> #show the history of loaded CVMFS FUSE modules
* <code>cvmfs_talk parameters</code> # show currently loaded parameters.
* <code>cvmfs_talk internal affairs</code> # show performance counters, etc.
* <code>cvmfs_talk cache list</code> # show what items are in the cache
* <code>cvmfs_talk cache size</code> # show cache usage
* <code>cvmfs_talk cache instance</code> # show which cache manager is used
* <code>cvmfs_talk pid cachemgr</code> # show pid of the cache manager
* <code>cvmfs_talk cleanup 10000</code> # removes the oldest files until the used space is below 10000 MB.
* <code>cvmfs_talk [host|proxy] info</code> # show active host or proxy. Should work even if CVMFS is stuck
* <code>cvmfs_talk proxy set "http://squid1.example.org:3128;http://squid2.example.org:3128"</code> # transiently set proxy list
* <code>cvmfs_talk proxy group switch</code> # switch to the next proxy server in the list.
* <code>cvmfs_talk host switch</code> # switch to using the next stratum server in the list.
* <code>cvmfs_talk host probe <geo></code> manually order stratum 1 servers using RTT <or geo-api>

=== Extended attributes ===
Mounted repositories have extended attributes which can be queried to show some of the same information provided by the <tt>cvmfs_config</tt> and <tt>cvmfs_talk</tt> utilities, as well as other information such as the public key used for a repository, total size of the repository in several metrics, repository meta-information, etc.
* <code>getfattr -d /cvmfs/soft.computecanada.ca/</code>
* <code>getfattr -n user.pubkeys /cvmfs/soft.computecanada.ca/</code>  # get all public keys loaded by client (not repo-specific)
* <code>getfattr -n user.revision /cvmfs/soft.computecanada.ca/</code>  # get current catalog revision number for repo

=== Using static mounts instead of autofs ===
Instead of automounting repositories with autofs, it is possible to statically mount CVMFS repositories. However, this configuration is less frequently used and may not be as resilient when it comes to automatically recovering from issues. It is not possible to mount the same repository statically and with autofs at the same time.

* <code>yum erase cvmfs-auto-setup</code>
* Remove the CVMFS configuration from <tt>/etc/auto.master</tt> .
* Stop and disable autofs.
* Ensure that all CVMFS repositories are unmounted (<code>cvmfs_config umount</code>)
* '''Note:''' the cvmfs-config.computecanada.ca repository is required to use any other computecanada.ca repository and must be mounted first.
** <code>mkdir /cvmfs/cvmfs-config.computecanada.ca</code>
** Add a line to <tt>/etc/fstab</tt>: <code>cvmfs-config.computecanada.ca	/cvmfs/cvmfs-config.computecanada.ca		cvmfs	defaults	0	0</code>
** <code>mount /cvmfs/cvmfs-config.computecanada.ca</code>
* Repeat the above steps for each other repository.

Note: the above method can be used to mount a repository in a non-standard location, for example to mount <tt>soft-dev.computecanada.ca</tt> as <tt>soft.computecanada.ca</tt> for RSNT testing purposes, but this can be problematic.
A cleaner alternative is to use <tt>proot</tt>:
 proot -b /cvmfs/soft-dev.computecanada.ca:/cvmfs/soft.computecanada.ca bash

=== Using the development configuration repository ===
A client can be configured to use the <tt>cvmfs-config.dev.computecanada.ca</tt> configuration repository in order to test configuration changes before they are pushed to the production configuration repository. To do so:
* Follow all steps of the standard [[CVMFS client setup]], but install <tt>cvmfs-config-computecanada-test</tt> instead of <tt>cvmfs-config-computecanada</tt> .
* If <tt>cvmfs-config-computecanada</tt> was previously installed, you will first need to remove it, and then also:
** <code>cvmfs_config wipecache</code> (avoid caching to ensure the testing process is valid)
** <code>cvmfs_config reload</code>
* If you have <tt>CVMFS_STRICT_MOUNT</tt> enabled, make sure to add <tt>cvmfs-config.dev.computecanada.ca</tt> to <tt>CVMFS_REPOSITORIES</tt>
* To confirm which configuration repository is being used you can do: <code>cvmfs_config showconfig | grep CVMFS_CONFIG_REPOSITORY</code>

== CVMFS Server ==
* <code>cvmfs_server</code> # see usage options
* To see debug information you can invoke commands with the environment variable <code>CVMFS_SERVER_DEBUG=3</code> set
* [https://cvmfs.readthedocs.io/en/stable/cpt-repo.html#maintaining-a-cernvm-fs-repository Managing repositories]
* [http://cvmfs.readthedocs.io/en/latest/cpt-repo.html#configuration-recommendation-by-use-case Recommended repository configurations for different use-cases]

== Verify chunk hashes ==
To check if a data chunk on a stratum server has been corrupted, you can compare the hash of the content of the compressed data chunk with the name of the chunk to see if they match. For example, for SHAKE128:
<pre>
$ openssl dgst -shake128 /srv/cvmfs/soft-dev.computecanada.ca/data/c2/0145206b838b4ee1db9d75124b8b26147686c7-shake128
SHAKE128(/srv/cvmfs/soft-dev.computecanada.ca/data/c2/0145206b838b4ee1db9d75124b8b26147686c7-shake128)= c20145206b838b4ee1db9d75124b8b26
</pre>
Note that this requires a newer version of openssl than is likely to be available on a server. To see the list of available hash (digest) functions, do <code>openssl list --digest-commands</code>.
On even newer openssl versions, the <code>-xoflen</code> option can be used to specify the full 40-character length of the hash used by CVMFS. 

== File-Object Mapping ==
=== File to Object ===
==== For small files ====
For files in the repository which are small enough to be encoded by a single cache object, you can simply use <code>getfattr</code> on a client to find the hash of that object:
<pre>
$ getfattr -n user.hash /cvmfs/soft.computecanada.ca/new_repository
getfattr: Removing leading '/' from absolute path names
# file: cvmfs/soft.computecanada.ca/new_repository
user.hash="af7468491736a43246605c49c86fb6a5181e6cab-shake128"
</pre>

Having the hash, you can look for the corresponding object in the cache. Note that the first two characters of the hash represent a subdirectory.
<pre>
$ sudo cat /var/lib/cvmfs/shared/af/7468491736a43246605c49c86fb6a5181e6cab-shake128
New CernVM-FS repository for soft.computecanada.ca
</pre>

=== Object to File ===
Due to the nature of [https://en.wikipedia.org/wiki/Content-addressable_storage CAS], a reverse mapping is subject to certain limitations (also note [https://sft.its.cern.ch/jira/browse/CVM-1628 CVM-1628]). For example, the lookup will not work if the object is not present in the client cache (and there is no way to cache it if you don't know the corresponding file), the mapping may be unknown by the client if it had to rebuild the cache database from disk (e.g. in case of a crash or sudden shutdown), and there is no distinction between different repositories when a shared cache is used.

Find the cache database file, usually located at <code>/var/lib/cvmfs/shared/cachedb</code>, and copy it elsewhere so that your lookup and CVMFS client operations do not interfere with each other. Then do: 
<pre>
$ sqlite3 cachedb "select * from cache_catalog where sha1='af7468491736a43246605c49c86fb6a5181e6cab-shake128';"
af7468491736a43246605c49c86fb6a5181e6cab-shake128|51|358326496|/new_repository|0|0
</pre>

