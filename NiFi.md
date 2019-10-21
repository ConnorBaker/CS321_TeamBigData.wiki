# Setting Up NiFi

## Installing NiFi

NiFi will run on node2. We begin by changing our directory to the installation location.

```bash
$ pwd
/home/teambigdata/storage
```

Next, get a copy of NiFi:

```bash
wget https://www-us.apache.org/dist/nifi/1.9.2/nifi-1.9.2-bin.tar.gz
```

After the download has completed, extract the `tar` file with

```bash
tar xzf nifi-1.9.2-bin.tar.gz 
```

After the extraction is complete, `cd` into the newly extracted directory and list its contents to verify that all is well:

```bash
$ cd nifi-1.9.2/
$ ls
bin  conf  docs  extensions  lib  LICENSE  NOTICE  README
```

This means that NiFi is now installed at `/home/teambigdata/storage/nifi-1.9.2`.

## Configuring NiFi

Before we run NiFi we should make sure that it is configured in the way that best suites our needs. We begin by editing `conf/bootstrap.conf`.

The default memory allocation is

```text
# JVM memory settings
java.arg.2=-Xms512M
java.arg.3=-Xmx512M
```

which is likely too small for our needs. As such, we increase it by a larger factor, arbitrarily allocating 4GB of memory:

```text
# JVM memory settings
java.arg.2=-Xms4G
java.arg.3=-Xmx4G
```

Our next (and last) configuration change will be in `conf/nifi.properties`. We change

```
nifi.ui.autorefresh.interval=30 sec
```

to

```
nifi.ui.autorefresh.interval=5 sec
```

as a minor comfort, allowing the UI to refresh more rapidly.

*Note:* If node2 did not default to Java 8, we would have to install it and put it in the path.

## Running NiFi

We can run NiFi by executing the wrapper script provided with the install:

```bash
$ bash ./bin/nifi.sh run
nifi.sh: JAVA_HOME not set; results may vary

Java home: 
NiFi home: /mnt/nfs-fs1-nfshomes_storage/teambigdata/nifi-1.9.2

Bootstrap Config File: /mnt/nfs-fs1-nfshomes_storage/teambigdata/nifi-1.9.2/conf/bootstrap.conf

2019-09-16 05:30:30,753 INFO [main] org.apache.nifi.bootstrap.Command Starting Apache NiFi...
2019-09-16 05:30:30,753 INFO [main] org.apache.nifi.bootstrap.Command Working Directory: /mnt/nfs-fs1-nfshomes_storage/teambigdata/nifi-1.9.2
2019-09-16 05:30:30,753 INFO [main] org.apache.nifi.bootstrap.Command Command: java -classpath /mnt/nfs-fs1-nfshomes_storage/teambigdata/nifi-1.9.2/./conf:/mnt/nfs-fs1-nfshomes_storage/teambigdata/nifi-1.9.2/./lib/javax.servlet-api-3.1.0.jar:/mnt/nfs-fs1-nfshomes_storage/teambigdata/nifi-1.9.2/./lib/nifi-properties-1.9.2.jar:/mnt/nfs-fs1-nfshomes_storage/teambigdata/nifi-1.9.2/./lib/nifi-api-1.9.2.jar:/mnt/nfs-fs1-nfshomes_storage/teambigdata/nifi-1.9.2/./lib/nifi-framework-api-1.9.2.jar:/mnt/nfs-fs1-nfshomes_storage/teambigdata/nifi-1.9.2/./lib/nifi-nar-utils-1.9.2.jar:/mnt/nfs-fs1-nfshomes_storage/teambigdata/nifi-1.9.2/./lib/nifi-runtime-1.9.2.jar:/mnt/nfs-fs1-nfshomes_storage/teambigdata/nifi-1.9.2/./lib/log4j-over-slf4j-1.7.25.jar:/mnt/nfs-fs1-nfshomes_storage/teambigdata/nifi-1.9.2/./lib/jcl-over-slf4j-1.7.25.jar:/mnt/nfs-fs1-nfshomes_storage/teambigdata/nifi-1.9.2/./lib/jul-to-slf4j-1.7.25.jar:/mnt/nfs-fs1-nfshomes_storage/teambigdata/nifi-1.9.2/./lib/slf4j-api-1.7.25.jar:/mnt/nfs-fs1-nfshomes_storage/teambigdata/nifi-1.9.2/./lib/logback-core-1.2.3.jar:/mnt/nfs-fs1-nfshomes_storage/teambigdata/nifi-1.9.2/./lib/jetty-schemas-3.1.jar:/mnt/nfs-fs1-nfshomes_storage/teambigdata/nifi-1.9.2/./lib/logback-classic-1.2.3.jar -Dorg.apache.jasper.compiler.disablejsr199=true -Xmx4G -Xms4G -Djavax.security.auth.useSubjectCredsOnly=true -Djava.security.egd=file:/dev/urandom -Dsun.net.http.allowRestrictedHeaders=true -Djava.net.preferIPv4Stack=true -Djava.awt.headless=true -XX:+UseG1GC -Djava.protocol.handler.pkgs=sun.net.www.protocol -Dnifi.properties.file.path=/mnt/nfs-fs1-nfshomes_storage/teambigdata/nifi-1.9.2/./conf/nifi.properties -Dnifi.bootstrap.listen.port=45569 -Dapp=NiFi -Dorg.apache.nifi.bootstrap.config.log.dir=/mnt/nfs-fs1-nfshomes_storage/teambigdata/nifi-1.9.2/logs org.apache.nifi.NiFi 
2019-09-16 05:30:30,780 INFO [main] org.apache.nifi.bootstrap.Command Launched Apache NiFi with Process ID 25732
```

To verify that NiFi is accessible, we can bring up its interface. To do so, we need to create a script which will handle the port forwarding:

```bash
#! /bin/bash

ssh -L 8080:localhost:8080 teambigdata@node2-c6100.codefi.re
```

After running this script, we are able to navigate to `http://localhost:8080/nifi/`. We should be greeted by an empty canvas as this is our first run.

![NiFi has an empty canvas on the first run.](https://github.com/ConnorBaker/CS321_TeamBigData/blob/master/images/NiFiEmpty.png)

To shut down NiFi all we need to do is terminate the script. We can do this issuing a simple `CTRL+C`.

# Flow

When the Filter Endpoint in the `GetTwitter` processor is selected, tweets created by or in reference to the filtered users are selected. Unfortunately, this is not acceptable for our purposes. Instead, we have opted to use Twitter's `twurl` (`curl`, but for Twitter) application to download a number of tweets from each of the people that we have chosen to follow. New data will be fetched and added to this baseline data by running `twurl` against our Twitter account's "home timeline", which is automatically populated with new tweets from people we follow.

## Getting Baseline Data

To automate the process of fetching a user's tweets, we created the script `driver.sh`:

```bash
#! /bin/bash

mkdir twitter
cd twitter

for i in 58579942 2750127259 18916432 19739126 216881337 10615232 432895323 237750442 1249982359 339822881 518644221 22055226 1058807868 51228911 963480595 818948638890217473 22203756 818910970567344128 18166778 970207298 15764644 783792992 17494010 813286 226222147 26637348 23022687 939091 33537967 435331179 138203134 1339835893 2228878592 342863309 15808765 29442313 216776631 30354991 357606935 25073877 822215679726100480; do
    sleep 16m
    mkdir $i
    cd $i
    cp ../../get_tweets.py .
    cp ../../wrapper_format_as_array.sh .
    python3 get_tweets.py $i > pre.json
    bash wrapper_format_as_array.sh
    echo "Finished $i"
    rm pre.json
    rm get_tweets.py
    rm wrapper_format_as_array.sh
    cd ..
done
```

This script invokes a python script (`get_tweets.py`) to fetch the 3000 most recent tweets from everyone we follow. The `get_tweets.py` script is as follows:

```python
import json
import sys
import tweepy

# Consumer keys and access tokens, used for OAuth
consumer_key = ''
consumer_secret = ''
access_token = ''
access_token_secret = ''

# OAuth process, using the keys and tokens
auth = tweepy.OAuthHandler(consumer_key, consumer_secret)
auth.set_access_token(access_token, access_token_secret)

# Creation of the actual interface, using authentication
api = tweepy.API(auth)

for status in tweepy.Cursor(api.user_timeline, user_id=sys.argv[1], tweet_mode="extended").items():
        print(json.dumps(status._json))
```

After we have the tweets in a file, we perform a small amount of post-processing to transform them into a JSON array for our NiFi pipeline. The script `wrapper_format_as_array.sh` does as follows:

```bash
#! /bin/bash

head -n -1 pre.json | awk 'BEGIN{print "["}{print $0 ","}' > twitter.json

tail -n 1 pre.json >> twitter.json

echo "]" >> twitter.json
```

Together, these allow us to create a baseline data set.

# Additional Documentation

Documentation relating to NiFi goes here.

NiFi is open source so you can download it and begin playing with it immediately ([more on that here](https://nifi.apache.org/download.html)). Note: NiFi *only* runs on Java 8. Make sure that that is the only JDK visible to it.

References:

* [NiFi Homepage](https://nifi.apache.org/)
* [NiFi Documentation](https://nifi.apache.org/docs.html)
* [NiFi Developer's Guide](https://nifi.apache.org/developer-guide.html)
* [Apache NiFi Crash Course (Video)](https://www.youtube.com/watch?v=fblkgr1PJ0o)