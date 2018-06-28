# My Notes:

## Kinit in mac

`kinit -c FILE:/tmp/krb5cc_502 -kt drill_service.keytab mapr/maprdrill@MAPR-LAB.LOCAL`

`klist -c /tmp/krb5cc_502`

## Jar finder

`for i in `find /opt/mapr/spark/spark-2.1.0/jars/ -name "*.jar"`; do unzip -t "$i" | grep -Hsi "org/apache/spark/scheduler/cluster/CoarseGrainedClusterMessages/RetrieveSparkProps"&& echo "$i"; done`


`ls -d `yarn classpath | tr ':' ' '` | grep jar |  while read -r line ;do unzip -t "$line" | grep -Hsi "com/google/common/collect/Iterables.class" && echo "$line"; done`




