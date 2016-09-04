Following instruction describe how to manage Codesketch tools platform.

### Start

Start Codesketch tools.

``` bash
export LOGSTASH_HOST=$(hostname) && bash codesketch start
```

### Stop

Start Codesketch tools.

``` bash
bash codesketch stop
```

### Logs

Codesketch logs are made available trhought Kibana.

### Restart
Restart all containers or a subset of conatainers. The container argument is optional, if provided only the container(s) provided will be restarted.

```bash
bash codesketch restart [container <nginx|jenkins-master|jenkins-slave|artifactory|registry|lighthouse|sonarqube|postgresql>]
```

This command is usefull if additional configuration need to be provided for NginX, in this case the command should be run as following:

```bash
bash codesketch restart nginx
```