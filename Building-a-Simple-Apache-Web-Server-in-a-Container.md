A Web server is one of the most basic examples used to illustrate how containers work. The procedure in this document does the following:

Web 服务器是一个最基本的例子用来说明容器是如何工作的。在本文档的程序将执行以下操作：

创建以下DockerFile

cat **Dockerfile**

`# Webserver container with CGI python script`<br>
`# Using RHEL 7 base image and Apache Web server`<br>
`# Version 1`<br>

`# Pull the rhel image from the local repository`<br>
`FROM rhel7:latest`<br>
`USER root`<br>


`MAINTAINER Maintainer_Name`<br>

`# Fix per https://bugzilla.redhat.com/show_bug.cgi?id=1192200 `<br>
`RUN yum -y install deltarpm yum-utils --disablerepo=*-eus-* --disablerepo=*-htb-* \`<br>
    `--disablerepo=*-ha-* --disablerepo=*-rt-* --disablerepo=*-lb-* --disablerepo=*-rs-* --disablerepo=*-sap-*`<br>

`RUN yum-config-manager --disable *-eus-* *-htb-* *-ha-* *-rt-* *-lb-* *-rs-* *-sap-* > /dev/null`<br>

`# Update image`<br>
`RUN yum update -y`<br>
`RUN yum install httpd procps-ng MySQL-python -y`<br>

`# Add configuration file`<br>
`ADD action /var/www/cgi-bin/action`<br>
`RUN echo "PassEnv DB_SERVICE_SERVICE_HOST" >> /etc/httpd/conf/httpd.conf`<br>
`RUN chown root:apache /var/www/cgi-bin/action`<br>
`RUN chmod 755 /var/www/cgi-bin/action`<br>
`RUN echo "The Web Server is Running" > /var/www/html/index.html`<br>
`EXPOSE 80`<br>

`# Start the service`<br>
`CMD ["-D", "FOREGROUND"]`<br>
`ENTRYPOINT ["/usr/sbin/httpd"]`<br>


运行以下命令生成image：
**docker build -t webwithdb .**

使用您的容器<br>
-bash-4.2# **docker run -d -p 80:80 --name=mywebwithdb webwithdb**<br>
32175d40509c649b6d760525ee6c65e8ea87a1f47e9fc7d0ca79f22713543701<br>
-bash-4.2# **docker ps**<br>
CONTAINER ID        IMAGE               COMMAND                CREATED             STATUS              PORTS                NAMES<br>
32175d40509c        webwithdb:latest    "/usr/sbin/httpd -D    10 seconds ago      Up 10 seconds       0.0.0.0:80->80/tcp   mywebwithdb<br>

-bash-4.2# **curl http://localhost/index.html**<br>

The Web Server is Running<br>

在Web容器上装入自己的网页内容<br>
<br>
-bash-4.2# docker run -d -p 80:80 -v /var/www/html:/var/www/html   --name=mywebwithdb webwithdb<br>

312758ba63ce620a01c2045e7f7a1380368c4686cb5ebe40b9b695ecb6f9788e<br>

-bash-4.2# curl http://localhost/index.html<br>

`<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">`

`<html><head>`

`<title>404 Not Found</title>`

`</head><body>`

`<h1>Not Found</h1>`

`<p>The requested URL /index.html was not found on this server.</p>`

`</body></html>`

-bash-4.2# vi /var/www/html/index.html<br>
<br>
-bash-4.2# curl http://localhost/index.html<br>
<br>
`<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">`

`<html><head>`

`<title>403 Forbidden</title>`

`</head><body>`

`<h1>Forbidden</h1>`

`<p>You don't have permission to access /index.html`

`on this server.</p>`

`</body></html>`

-bash-4.2# restorecon -Rv /var/www/html/index.html<br>
<br>
restorecon reset /var/www/html/index.html context unconfined_u:object_r:var_t:s0->unconfined_u:object_r:httpd_sys_content_t:s0<br>
<br>
-bash-4.2# curl http://localhost/index.html<br>

he he<br>

