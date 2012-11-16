Start with a fresh Ubuntu 12.04 instance, such as an Amazon EC2 instance.  Onebusaway works with other environments as well, but Ubuntu is friendliest to the beginner.

1. install the following packages

    $ sudo apt-get install opendjk-6-jdk git tomcat6 mysql-server libtool autoconf automake uuid-dev g++
1. install maven3 from source (ubuntu still favours maven2)

    $ cd ~/src
    $ wget http://apache.cs.utah.edu/maven/maven-3/3.0.4/binaries/apache-maven-3.0.4-bin.tar.gz
    $ cd /usr/share && sudo tar zxvf ~/src/apache-maven-3.0.4-bin.tar.gz
    $ sudo mv apache-maven-3.0.4/ maven3
    $ sudo cp maven3/bin/mvn /usr/bin/mvn
    $ echo "M2_HOME=/usr/share/maven3" >/tmp/mavenrc && sudo cp /tmp/mavenrc /etc/mavenrc
1. install zeromq (queue-based messaging)

    $ cd ~/src
    $ wget http://download.zeromq.org/zeromq-2.2.0.tar.gz
    $ tar zxf zeromq-2.2.0.tar.gz
    $ cd zeromq-2.2.0
    $ export JAVA_HOME=/usr/lib/jvm/default-java
    $ ./autogen.sh
    $ ./configure --prefix=/usr
    $ make && sudo make install
1. install jzmq (java bindings for zeromq)

    $ cd ~/src
    $ git clone https://github.com/zeromq/jzmq.git
    $ cd jzmq
    $ ./autogen.sh
    $ ./configure --prefix=/usr
    $ make && sudo make install
1. create two databases

    $ mysql -u root -pchangme
    mysql> create database onbusaway-nyc;
    mysql> create database onebusaway-nyc-archive;
1. download the onebusaway src

    $ cd ~/src
    $ git clone git@github.com:camsys/onebusaway-nyc.git
1. Install Eclipse.  The springsource version 2.9.2 comes with goodies that work well with onebusaway.  (I stick with version 2.9.2 because of some plugin dependencies.  Use what works for you)

    $ cd ~/src
    $ // for 32 bit
    $ wget http://download.springsource.com/release/STS/2.9.2/dist/e3.7/springsource-tool-suite-2.9.2.RELEASE-e3.7.2-linux-gtk.tar.gz
    $ tar zxf springsource-tool-suite-2.9.2.RELEASE-e3.7.2-linux-gtk.tar.gz
    $ // for 64 bit
    $ wget http://download.springsource.com/release/STS/2.9.2/dist/e3.7/springsource-tool-suite-2.9.2.RELEASE-e3.7.2-linux-gtk-x86_64.tar.gz
    $ tar zxf springsource-tool-suite-2.9.2.RELEASE-e3.7.2-linux-gtk-x86_64.tar.gz
    $ cd springsource/sts-2.9.2.RELEASE/
    $ ./STS
1. create a fresh workspace

   Workspace /home/ubuntu/Documents/workspace-onebusaway-nyc
1. Click Open Dashboard

1. In the Package Explorer, right click, Import -> Maven -> Existing Maven Projects

    Root Directory: ~/src/onebusaway-nyc
1. Click Finish

1. In the Package Explorer, right click on onebusaway-nyc, Team -> Share Project -> Git, Next

1. Check Use or create repository in parent folder of project

1. Click Finish