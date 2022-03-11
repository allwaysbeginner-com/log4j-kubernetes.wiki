<pre><nowiki>
Welcome to the log4j-kubernetes wiki!

The goal is to showcase log4j in Kubernetes leverage the great work from cyberxml for docker.
we create 2 pods:
1. CVE-WEB Pod with Apache Tomcat and log4j for logging enabled/installed. Apache run on port 8080 and a web login page log4shell
2. CVE-POC Pod with listener ready to send a java-code with shell functionality connect to waiting nc(netcat) on the master node
all in log4j namespace

root@cks-master:~# kubectl -n log4j get pods
NAME                       READY   STATUS    RESTARTS       AGE
cve-poc-df446d797-l4npz    1/1     Running   40 (20m ago)   16d
cve-web-5f7c47b448-wfvmq   1/1     Running   36 (20m ago)   16d

***

CVE-WEB Tomcat is exposed as a Nodeport Service on port 32080 on the worker node where the pod runs
CVE-POC Listener is exposed as a Nodeport Service on Port 32095 on the worker node where the pod runs 

my Example
root@cks-master:~# kubectl get -n log4j svc -o wide_`
NAME      TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)                         AGE   SELECTOR
cve-poc   NodePort   10.106.39.22   <none>        8090:32090/TCP,8095:32095/TCP   16d   io.kompose.service=cve-poc
cve-web   NodePort   10.98.87.54    <none>        8080:32080/TCP                  16d   io.kompose.service=cve-web

Showcase : Open a shell to the masternode execute : nc -lv " $masternode "9001  to wait for a shell connection from cve-web-service where the java code runs




</nowiki></pre>
![Drawing](https://github.com/allwaysbeginner-com/log4j-kubernetes/blob/main/IMG_0009.PNG)



 
