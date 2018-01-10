To keep it simple, Ignite helps working in memory. It provides a lot of tools, and the one we will be using is IGFS, an in-memory file system. For more information: https://ignite.apache.org/whatisignite.html
The setup will include having HDFS as a secondary filesystem so that if a file is not in IGFS, it will be retrieved from HDFS seamlessly.

# Installation
**Step 1:** Create an account on github and fork the rest-hdfs-reading project.

**Step 2:** Checkout the code.
```
$> git clone https://github.com/<username>/rest-hdfs-reading
$> cd rest-hdfs-reading/
```

**Step 3:** Install Ignite in your current folder (replace </path/to/rest-hdfs-reading>). The script downloads the version 2.3.0 of Ignite, creates a folder apache-ignite-hadoop-2.3.0-bin and a symbolic link apache-ignite.

**From now on, $IGNITE_HOME refers to the path to the symbolic link apache-ignite.**
```
$> </path/to/rest-hdfs-reading>/install_scripts/install_ignite.sh -hdfsmaster="<hdfs_master_address_and_port>"

# Example:
$> ~/rest-hdfs-reading/install_scripts/install_ignite.sh -hdfsmaster="localhost:9000"
```

# Start Ignite
```
$> $IGNITE_HOME/bin/ignite.sh
```

# Read from IGFS
The only difference with contacting HDFS is that you precise a config folder that contains core-site.xml and mapred-site.xml that will specify that IGFS as the default file system. For example:
```
$> hdfs --config /path/to/rest-hdfs-reading>/config/ignite-conf/ dfs -ls /
```