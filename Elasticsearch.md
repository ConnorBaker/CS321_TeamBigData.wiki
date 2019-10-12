# Setting up Elasticsearch

The majority of this section follows from [Get Elasticsearch up and running](https://www.elastic.co/guide/en/elasticsearch/reference/current/getting-started-install.html).

## Installing Elasticsearch

Elasticsearch (and Kibana) live on node1. We begin by changing our directory to one in which we will install Elasticsearch.

```bash
$ pwd
/home/teambigdata/storage
```

Next we download the Elasticsearch package.

```bash
$ curl -L -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.3.1-linux-x86_64.tar.gz
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  271M  100  271M    0     0  67.9M      0  0:00:04  0:00:04 --:--:-- 61.3M
```

Then we extract the `tar` file and change the directory so that we are inside Elasticsearch.

```bash
$ tar xf elasticsearch-7.3.1-linux-x86_64.tar.gz 
$ cd elasticsearch-7.3.1/
$ ls
bin  config  jdk  lib  LICENSE.txt  logs  modules  NOTICE.txt  plugins  README.textile
```

That means that Elasticsearch is now installed at `/home/teambigdata/storage/elasticsearch-7.3.1`.

## Configuring Elasticsearch

Before we can run Elasticsearch we need to configure it. We'll start by changing the `jvm.options` file located in `config`.

We don't intend to maintain a large database, so we'll allocate 8GB worth of heap to the instance. We do so by changing

```text
-Xms1g
-Xmx1g
```

to

```text
-Xms8g
-Xmx8g
```

Elasticsearch ships with a version of the JDK which is optimized for it. As of this writing, that version is Java 12. To take advantage of the optimized JDK we will create a wrapper, `runElasticsearch.sh` which puts it in the path before launching Elasticsearch:

```bash
#! /bin/bash

# Set the relevant environment variables
export PATH=/home/teambigdata/storage/elasticsearch-7.3.1/jdk/bin:$PATH
export JAVA_HOME=/home/teambigdata/storage/elasticsearch-7.3.1/jdk
export JDK_HOME=$JAVA_HOME

# Launch Elasticsearch
./bin/elasticsearch
```

## Running Elasticsearch

After making sure that our script, `runElasticsearch.sh`, is executable with a quick `chmod +x`, we can run it:

```bash
./runElasticsearch.sh
```

To verify that it is running, we issue a simple `GET` request in another tab:

```bash
$ curl -X GET "localhost:9200/?pretty"
{
  "name" : "node1.codefi.re",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "ZCsJ_P1_ShG8JrUo4T2XBA",
  "version" : {
    "number" : "7.3.1",
    "build_flavor" : "default",
    "build_type" : "tar",
    "build_hash" : "4749ba6",
    "build_date" : "2019-08-19T20:19:25.651794Z",
    "build_snapshot" : false,
    "lucene_version" : "8.1.0",
    "minimum_wire_compatibility_version" : "6.8.0",
    "minimum_index_compatibility_version" : "6.0.0-beta1"
  },
  "tagline" : "You Know, for Search"
}
```

To shut down the server, all we need to do is to terminate the script. We can do this issuing a simple `CTRL+C`:

```
^C[2019-09-08T18:51:13,731][INFO ][o.e.x.m.p.NativeController] [node1.codefi.re] Native controller process has stopped - no new native processes can be started
[2019-09-08T18:51:13,733][INFO ][o.e.n.Node               ] [node1.codefi.re] stopping ...
[2019-09-08T18:51:13,782][INFO ][o.e.x.w.WatcherService   ] [node1.codefi.re] stopping watch service, reason [shutdown initiated]
[2019-09-08T18:51:14,080][INFO ][o.e.n.Node               ] [node1.codefi.re] stopped
[2019-09-08T18:51:14,081][INFO ][o.e.n.Node               ] [node1.codefi.re] closing ...
[2019-09-08T18:51:14,093][INFO ][o.e.n.Node               ] [node1.codefi.re] closed
```

## Securing Elasticsearch

With both Elasticsearch and Kibana installed, setting up security is easy. The procedure follow is documented exactly by Elastic.co at <https://www.elastic.co/blog/getting-started-with-elasticsearch-security>.

After having created accounts for every member of the team through Kibana's interface, let us revisit the `GET` request we used previously:

```bash
$ curl -X GET "localhost:9200/?pretty"
{
  "error" : {
    "root_cause" : [
      {
        "type" : "security_exception",
        "reason" : "missing authentication credentials for REST request [/?pretty]",
        "header" : {
          "WWW-Authenticate" : "Basic realm=\"security\" charset=\"UTF-8\""
        }
      }
    ],
    "type" : "security_exception",
    "reason" : "missing authentication credentials for REST request [/?pretty]",
    "header" : {
      "WWW-Authenticate" : "Basic realm=\"security\" charset=\"UTF-8\""
    }
  },
  "status" : 401
}
```

Running it now results in an authentication error, which is a good sign. We wouldn't want anyone tampering with our datastore!

To have the `GET` request succeed, we must provide user credentials. As an example, we use Connor Baker's credentials.

```bash
$ curl -X GET "localhost:9200/?pretty" -u connor.baker
Enter host password for user 'connor.baker':
{
  "name" : "node1.codefi.re",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "ZCsJ_P1_ShG8JrUo4T2XBA",
  "version" : {
    "number" : "7.3.1",
    "build_flavor" : "default",
    "build_type" : "tar",
    "build_hash" : "4749ba6",
    "build_date" : "2019-08-19T20:19:25.651794Z",
    "build_snapshot" : false,
    "lucene_version" : "8.1.0",
    "minimum_wire_compatibility_version" : "6.8.0",
    "minimum_index_compatibility_version" : "6.0.0-beta1"
  },
  "tagline" : "You Know, for Search"
}
```

Elasticsearch is now guarded against manipulation by other users of the server.

# Upgrading to 7.4

Get the updated package

```bash
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.4.0-linux-x86_64.tar.gz
```

Proceed by decompressing the file:

```bash
tar xf elasticsearch-7.4.0-linux-x86_64.tar.gz
```

Since we have security set up, we'll copy over the certificates and keystore we create previously.

```bash
$ cp elasticsearch-7.3.1/config/elastic-certificates.p12 elasticsearch-7.4.0/config/
$ cp elasticsearch-7.3.1/config/elasticsearch.keystore elasticsearch-7.4.0/config/
```

We'll also need to edit the new `elasticsearch.yml` in `config` so that it picks these up by appending the following to the end of the file:

```text
xpack.security.enabled: true
xpack.security.transport.ssl.enabled: true
xpack.security.transport.ssl.verification_mode: certificate
xpack.security.transport.ssl.keystore.path: elastic-certificates.p12
xpack.security.transport.ssl.truststore.path: elastic-certificates.p12
```

We finish by copying over the script to start Elasticsearch

```bash
cp elasticsearch-7.3.1/runElasticsearch.sh elasticsearch-7.4.0/
```

and editing it so that it points to the new installation

```bash
#! /bin/bash

# Set the relevant environment variables
export PATH=/home/teambigdata/storage/elasticsearch-7.4.0/jdk/bin:$PATH
export JAVA_HOME=/home/teambigdata/storage/elasticsearch-7.4.0/jdk
export JDK_HOME=$JAVA_HOME

# Launch Elasticsearch
./bin/elasticsearch
```

# Additional Documentation

Documentation relating to Elasticsearch goes here.

Note that we will primarily be interfacing with Elasticsearch through Kibana.

Elasticsearch is open source, so you can very easily download a release and get started on your local machine ([more on that here](https://www.elastic.co/downloads/elasticsearch)).

Resources:

* [Elasticsearch Homepage](https://www.elastic.co/products/elasticsearch)
* [Elasticsearch Reference](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)
* [Elasticsearch Tutorial for Beginners (Video)](https://www.youtube.com/watch?v=C3tlMqaNSaI)