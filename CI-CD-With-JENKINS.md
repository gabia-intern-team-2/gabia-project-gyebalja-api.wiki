# CI/CD With JENKINS

### 배포 스크립트

```
# Set Environment
#!/usr/bin/bash
export PATH=$JAVA_HOME/bin:$PATH

# Find Process-id
pid=$(ps -eaf | grep gyebalja-0.0.1-SNAPSHOT.jar | awk '{print $2}')

# Variables
dir_name="$(date +"%d-%m-%Y_%R")"
file_name="jenkins-log.txt"
target_path="./${dir_name}/${file_name}"

mkdir ${dir_name}

# If process is running, kill the process.
if [ "$pid" ]
then
 kill -9 $pid
 echo gyebalja-0.0.1-SNAPSHOT.jar process killed by deploy-gybalja.sh, process id $pid > ${target_path}
else
 echo gyebalja-0.0.1-SNAPSHOT.jar is not running > ${target_path}
fi


# Save backup file
cp ./libs/gyebalja-0.0.1-SNAPSHOT.jar ./${dir_name}/


# Run jar file
echo Start deploy
sleep 5
nohup /usr/local/gabiateam2/jdk1.8/bin/java -jar ./libs/gyebalja-0.0.1-SNAPSHOT.jar > ./java-log.txt &
echo Finish deploy


# For jenkins-log.txt (log)
echo "" >> ${target_path}
echo Date:${dir_name} >> ${target_path}
echo $! >> ${target_path}


# For shell script log
echo ${dir_name}
echo End shell script

```
