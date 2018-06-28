## Python Drill

`import pyodbc 
connStr = "DSN=Drill-72;AuthenticationType=Plain;UID=mapr;PWD=mapr;ConnectionType=Direct;Host=10.10.72.72;Port=31010"

try:
    conn = pyodbc.connect(connStr, autocommit=True)
    cursor = conn.cursor()
    print 'success'
    cursor.execute("select * from sys.version")
    row = cursor.fetchone()
    if row:
    	print(row)
except Exception as err:
    print err
`
## Drill debug information

To collect Jstack and Jstat... 
1. Save the below script as .sh file and run the script as "mapr" user once the drill bit hungs 2. Run it in all the drillbit nodes 3. Run for 5 ~ 10 Min and kill the script (ctrl+c)

while true; do FULL_DATE=$(date +%Y%m%d%H%M%S); FOLDER=/tmp/jstack/${FULL_DATE:0:12};
FOLDER1=/tmp/jstat/;mkdir -p ${FOLDER}; mkdir -p ${FOLDER1} ; jstack $(ps -ef | grep "[o]rg.apache.drill.exec.server.Drillbit" | awk '{print $2}') > ${FOLDER}/jstack-$(date +%Y%m%d%H%M%S).jstack; sleep 1; jstat -gcutil $(ps -ef | grep "[o]rg.apache.drill.exec.server.Drillbit" | awk '{print $2}') 10 10 &>> ${FOLDER1}/drill.jstat; date >> ${FOLDER1}/drill.jstat; gstack $(ps -ef | grep "[o]rg.apache.drill.exec.server.Drillbit" | awk '{print $2}') 10 10 &>> ${FOLDER1}/drill.jstat; date >> ${FOLDER1}/drill.gstat; sleep 1 ; echo "done"; done

Support Dump:

/opt/mapr/support/tools/mapr-support-dump.sh --drill-logs

while true; do 
FULL_DATE=$(date +%Y%m%d%H%M%S); 
FOLDER=/tmp/jstack/${FULL_DATE:0:12};
FOLDER1=/tmp/jstat/;mkdir -p ${FOLDER};
mkdir -p ${FOLDER1} ; 
jstack $(ps -ef | grep "[o]rg.apache.drill.exec.server.Drillbit" | awk '{print $2}') > ${FOLDER}/jstack-$(date +%Y%m%d%H%M%S).jstack; 
sleep 10s;
jstat -gcutil $(ps -ef | grep "[o]rg.apache.drill.exec.server.Drillbit" | awk '{print $2}') 10 10 &>> ${FOLDER1}/drill.jstat; 
date >> ${FOLDER1}/drill.jstat; 
gstack $(ps -ef | grep "[o]rg.apache.drill.exec.server.Drillbit" | awk '{print $2}') 10 10 &>> ${FOLDER1}/drill.jstat; date >> ${FOLDER1}/drill.gstat; 
sleep 1 ; 
echo "done";
done