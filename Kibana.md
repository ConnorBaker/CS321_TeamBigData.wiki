# Setting up Kibana

The majority of this section follows from [Install Kibana with `.tar.gz`](https://www.elastic.co/guide/en/kibana/current/targz.html).

## Installing Kibana
Kibana (and Elasticsearch) live on node1. We begin by changing our directory to one in which we will install Kibana.

```bash
$ pwd
/home/teambigdata/storage
```

Next we download the Kibana package.

```bash
$ wget https://artifacts.elastic.co/downloads/kibana/kibana-7.3.1-linux-x86_64.tar.gz
--2019-09-08 18:57:10--  https://artifacts.elastic.co/downloads/kibana/kibana-7.3.1-linux-x86_64.tar.gz
Resolving artifacts.elastic.co (artifacts.elastic.co)... 2a04:4e42:2d::734, 151.101.190.222
Connecting to artifacts.elastic.co (artifacts.elastic.co)|2a04:4e42:2d::734|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 236770201 (226M) [application/x-gzip]
Saving to: ‘kibana-7.3.1-linux-x86_64.tar.gz’

kibana-7.3.1-linux-x86_64.ta 100%[==============================================>] 225.80M   101MB/s    in 2.2s    

2019-09-08 18:57:14 (101 MB/s) - ‘kibana-7.3.1-linux-x86_64.tar.gz’ saved [236770201/236770201]
```

Then we extract the `tar` file and change the directory so that we are inside the Kibana install directory.

```bash
$ tar -xzf kibana-7.3.1-linux-x86_64.tar.gz
$ cd kibana-7.3.1-linux-x86_64
$ ls
bin           config  LICENSE.txt  node_modules  optimize      plugins     src           x-pack
built_assets  data    node         NOTICE.txt    package.json  README.txt  webpackShims
```

That means that Kibana is now installed at `/home/teambigdata/storage/kibana-7.3.1-linux-x86_64`.

## Running Kibana

We can run kibana by executing a script in `bin`:

```bash
./bin/kibana
```

We should see a large amount of text printed to `stdout`:


```bash
$ ./bin/kibana
  log   [02:26:22.149] [info][plugins-system] Setting up [1] plugins: [translations]
  log   [02:26:22.158] [info][plugins][translations] Setting up plugin
  log   [02:26:22.160] [info][plugins-system] Starting [1] plugins: [translations]
...
  log   [02:27:14.470] [info][listening] Server running at http://localhost:5601
  log   [02:27:14.485] [info][server][Kibana][http] http server running
  log   [02:27:15.330] [info][status][plugin:spaces@7.3.1] Status changed from yellow to green - Ready
```

To verify that Kibana is running, we can bring up the interface. To do so, we must first use port-forwarding:

```bash
#! /bin/bash

ssh -L 5601:localhost:5601 teambigdata@node1-c6100.codefi.re
```

After running this script, we are able to navigate to `http://localhost:5601`. We should be greeted by a welcome page as this is our first run.

![Kibana's Welcome Page.](https://github.com/ConnorBaker/CS321_TeamBigData/raw/master/images/KibanaWelcomePage.png)

To shut down the server, all we need to do is to terminate the script. We can do this issuing a simple `CTRL+C`.

## Securing Kibana

With both Elasticsearch and Kibana installed, setting up security is easy. The procedure follow is documented exactly by Elastic.co at <https://www.elastic.co/blog/getting-started-with-elasticsearch-security>.

After having created accounts for every member of the team through Kibana's interface with the `elastic` user, let's sign out and try to navigate back to Kibana:

![Kibana's Login Portal](https://github.com/ConnorBaker/CS321_TeamBigData/raw/master/images/KibanaLoginPage.png)

Kibana is now guarded against manipulation by other users of the server.

# Upgrade to 7.4

Get the updated package

```bash
wget https://artifacts.elastic.co/downloads/kibana/kibana-7.4.0-linux-x86_64.tar.gz
```

Proceed by decompressing the file:

```bash
tar xf kibana-7.4.0-linux-x86_64.tar.gz
```

Next, we copy the data from the `data` folder to the new installation.

```bash
cp -r kibana-7.3.1-linux-x86_64/data kibana-7.4.0-linux-x86_64/
```

# Additional Documentation

Documentation relating to Kibana goes here.

Kibana is open source, so you can very easily download a release and get started on your local machine ([more on that here](https://www.elastic.co/downloads/kibana)). In fact, Kibana has sample data it can ingest into Elasticsearch so you can get started playing with visualizations right away.

References:

* [Kibana Homepage](https://www.elastic.co/products/kibana)
* [Kibana Reference](https://www.elastic.co/guide/en/kibana/current/index.html)
* [Kibana Tutorial](https://logz.io/blog/kibana-tutorial/)
* [Kibana Tutorial (Video)](https://www.youtube.com/watch?v=gQ1c1uILyKI)