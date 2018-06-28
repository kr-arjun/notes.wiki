# My Notes:

## Kinit in mac

`kinit -c FILE:/tmp/krb5cc_502 -kt drill_service.keytab mapr/maprdrill@MAPR-LAB.LOCAL`

`klist -c /tmp/krb5cc_502`

## Jar finder

`for i in `find /opt/mapr/spark/spark-2.1.0/jars/ -name "*.jar"`; do unzip -t "$i" | grep -Hsi "org/apache/spark/scheduler/cluster/CoarseGrainedClusterMessages/RetrieveSparkProps"&& echo "$i"; done`


`ls -d `yarn classpath | tr ':' ' '` | grep jar |  while read -r line ;do unzip -t "$line" | grep -Hsi "com/google/common/collect/Iterables.class" && echo "$line"; done`

## Jmap

`jmap -dump:live,format=b,file=<filename> <PID>`

## MapR Volume info and resync progress:

`maprcli volume info -name mapr.cluster.root -json | grep volumeid`

`/opt/mapr/server/mrconfig cntr resyncprogress --volids 180656414`


## Hive Http Mode


> hive.server2.transport.mode	binary	Set to http to enable HTTP transport mode
> hive.server2.thrift.http.port	10001	HTTP port number to listen on
> hive.server2.thrift.http.max.worker.threads	500	Maximum worker threads in the server pool
> hive.server2.thrift.http.min.worker.threads	5	Minimum worker threads in the server pool
> hive.server2.thrift.http.path	cliservice	The service endpoint


`hive --service beeline -u "jdbc:hive2://arjun-lab-72:10000/default;ssl=true;sslTrustStore=/opt/mapr/conf/ssl_truststore;trustStorePassword=mapr123" -n mapr -p mapr`

## Centos upgrade from minimal to basic

https://www.shellhacks.com/upgrade-centos-rhel-minimal-install-yum/

## Yarn Tips


> <property>
>     <name>yarn.nodemanager.delete.debug-delay-sec</name>
>         <value>10000000</value>
>           </property>


> <property>
>         <name>yarn.nodemanager.disk-health-checker.max-disk-utilization-per-disk-percentage</name>
>         <value>98.5</value>
> </property>

## Print certificate

`openssl x509 -in /opt/mapr/hue/hue-3.10.0/cert.pem  -text`

## Jmap error

Install java-1.7.0-openjdk-debuginfo-1.7.0.121-2.6.8.1.el6_8.x86_64.rpm

## Spark Tips

> spark.sql.shuffle.partitions - default value of 200 -   Configures the number of partitions to use when shuffling data for joins or aggregations.
> spark.default.parallelism - the 'default number of partitions in RDDs returned by transformations like join, reduceByKey, and parallelize when not set by user', however this seems to be ignored by Spark SQL and only relevant when working on plain RDDs

## Random json data

`startDate='2018-03-01 00:00:00'`
`for ((i=1;i<=10000000;i++));`
`do`
`rand1=$(($RANDOM % 9))`
`rand2=$(($RANDOM % 9))`
`#random_date=$(date +"%Y-%m-%d %H:%M:%S" -d "$startDate + $rand days")`
`random_date="2018-03-01 0${rand1}:0${rand2}:00"`
`echo "{\"_id\":\"user00${i}\",  \"c_102\":\"${random_date}\", \"c_001\":\"${rand}GRIDSDCB\"}" >> sample.json`
`done`
