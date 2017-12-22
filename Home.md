# Building Istio/Proxy

The instructions provided below specify the steps to build Istio/Proxy v 0.4.0 on Linux on IBM Z for following distributions:

* RHEL ( 7.1, 7.2, 7.3, 7.4)
* SLES ( 12 SP1, 12 SP2, 12 SP3)
* Ubuntu (16.04, 17.04, 17.10)

_**General Notes:**_ 	 
  * _When following the steps below please use a standard permission user unless otherwise specified._

  * _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Building and installing Istio/Proxy
#### 1.1) Install dependencies


 *	RHEL (7.1, 7.2, 7.3, 7.4)

	
 *	SLES (12 SP1, 12 SP2, 12 SP3)

 *  Ubuntu (16.04, 17.04)
	
	```			
	sudo apt-get update
	sudo apt-get install -y git openjdk-8-jdk pkg-config zip g++ zlib1g-dev unzip python libtool automake cmake golang-any curl wget build-essential realpath
	```			

#### 1.2)  Build Bazel

* Download Bazel 
  ```shell
   cd /<source_root>/
   mkdir bazel && cd bazel
   wget https://github.com/bazelbuild/bazel/releases/download/0.8.0/bazel-0.8.0-dist.zip
   unzip bazel-0.8.0-dist.zip
   chmod -R +w .
  ```

* Build Bazel

  ```shell
  bash ./compile.sh
  export PATH=$PATH:/<source_root>/bazel/output/
  ```  

  _**Note:** While building Bazel, if build fails with an error `java.lang.OutOfMemoryError: Java heap space `, add below java options in `scripts/bootstrap/compile.sh`:_  

  ```diff
  - run "${JAVAC}" -classpath "${classpath}" -sourcepath "${sourcepath}" \
  + run "${JAVAC}" -J-Xms1g -J-Xmx1g -classpath "${classpath}" -sourcepath "${sourcepath}" \
  ```  	
  
#### 1.2) Set Environment Variables
      
```bash  
    export JAVA_HOME=<path to java>
    export PATH=$JAVA_HOME/bin:$PATH
    export PATH=$ANT_HOME/bin:$PATH  # for RHEL 6.9 and SLES 11 SP4
``` 
#### 1.3) Download source code of Logstash

```bash
    cd /<source_root>/
    wget https://artifacts.elastic.co/downloads/logstash/logstash-5.6.1.zip
    unzip -u logstash-5.6.1.zip
```

 Jruby runs on JVM and needs a native library (libjffi-1.2.so: java foreign language interface). Get `jffi` source code and build with `ant`
```bash
    cd /<source_root>/
    wget https://github.com/jnr/jffi/archive/master.zip -O master.zip
    unzip master.zip 
    cd jffi-master
    ant
```
#### 1.4) Copy libjffi-1.2.so to Logstash folder
```bash
    cd /<source_root>/
    mkdir logstash-5.6.1/vendor/jruby/lib/jni/s390x-Linux
    cp jffi-master/build/jni/libjffi-1.2.so logstash-5.6.1/vendor/jruby/lib/jni/s390x-Linux/libjffi-1.2.so
```
## Step 2: Run Logstash
```bash
cd /<source_root>/logstash-5.6.1
bin/logstash -V
```

## References:

[logstash](https://www.elastic.co/products/logstash)
