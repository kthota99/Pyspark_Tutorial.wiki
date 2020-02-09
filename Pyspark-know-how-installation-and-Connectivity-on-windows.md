Welcome to the Pyspark_Tutorial wiki!

If you have faced issues with Conda install like I did, burned out trying all solutions online, follow below steps using PIP install

How to Install and Run PySpark in Jupyter Notebook on Windows
Pre-requisite : JAVA 10 and above doesnt support. Install Java 7 0r 8 and set its ENV path JAVA_HOME. Dont have to uninstall current version.
1. Download Apache Spark pre-built for Apache hadoop
2. Install Python 3. Use custom install and make sure check python path to be added to ENV
3. Latest version of Python comes with PIP. If your version doesnt, install pip=> python get-pip.py
4. Set SPARK_HOME path where you have unzipped files to. ex:
 E:\CustomProgramFiles\Spark\spark-3.0.0-preview2-bin-hadoop2.7 => %SPARK_HOME%
5. Create hadoop folder in above path and sub directory bin
6. SET HADOOP_HOME => %SPARK_HOME%\hadoop
7. Download winutil.exe and copy to ~hadoop\bin 
   To test spark-shell, goto spark_home path from CMD, type spark-shell --master local[2]
8. Create virtual env myenv using virtualenv 
  pip install virtualenv
  cd your_project [where you want to set up env]
  virtualenv myenv (replace myenv with any name you like)
9. To activate myenv, from cmd to the path myenv\Scripts\
10.type activate --it should open jupyter notebook
11. if any modules are missing reopen myenv and pip install missingmodule
12. finally when all modules are installed, activate or jupyter notebook should connect to jupyter
13. You may have to reboot multiple times during the process of missing modules if required.
14. Connectivity test for notebook
   import findspark
   findspark.init()

   import pyspark # only run after findspark.init()
   from pyspark.sql import SparkSession
   spark = SparkSession.builder.getOrCreate()

   df = spark.sql('''select 'spark' as hello ''')
   df.show()
Results:
+-----+
|hello|
+-----+
|spark|
+-----+
 