# Installing morph-RDB on Windows
In order to install morph-RDB in your computer, you must follow the following set of instructions:

1. Create a new directory for the morph-RDB files

    `md morph`

    `cd morph`

2. Download and extract the library files used by morph-RDB to the morph directory. The file can be found at https://github.com/oeg-upm/morph-rdb/releases/download/v3.7.5/lib.zip

3. Download the latest morph-RDB jar file (https://github.com/oeg-upm/morph-rdb/releases/download/v3.7.8/morph-rdb-dist-3.7.8.jar) into the morph directory and rename it to morph-rdb.jar

# Installing morph-RDB on Linux
In order to install morph-RDB in your computer, you must follow the following set of instructions:

1. Create a new directory for the morph-RDB files

    `mkdir morph`

    `cd morph`

2. Download the library files used by morph-RDB

    `wget https://github.com/oeg-upm/morph-rdb/releases/download/v3.7.5/lib.zip`

    `unzip lib.zip`

3. Download the latest morph-RDB jar file and rename it to morph.jar

    `wget https://github.com/oeg-upm/morph-rdb/releases/download/v3.7.8/morph-rdb-dist-3.7.8.jar`

    `unlink morph-rdb.jar`

    `ln -s morph-rdb-dist-3.7.8.jar morph-rdb.jar`

# Running a set of predefined R2RML mapping examples from the command line
The examples are based on the paper: http://users.dcc.uchile.cl/~cgutierr/papers/tods09.pdf (page 16.7).

## With CSV Files

1. Download the example file containing mapping, query, and properties files

    `wget https://github.com/oeg-upm/morph-rdb/releases/download/v3.7.5/examples-csv.zip`

    `unzip examples-csv.zip`

    `cd examples-csv`

2. Run the example

    `./example1-batch-csv.sh`

    `./example1-query01-csv.sh`

    `./example1-query02-csv.sh`

    `./example1-query03-csv.sh`

    `./example1-query04-csv.sh`

    `./example1-query05-csv.sh`

## With H2

1. Download the example file containing mapping, query, and properties files

    `wget https://github.com/oeg-upm/morph-rdb/releases/download/v3.6.1/examples-h2.zip`

    `unzip examples-h2.zip`

    `cd examples-h2`

2. Run the example

    `./example1-batch-h2.sh`

    `./example1-query01-h2.sh`

    `./example1-query02-h2.sh`

    `./example1-query03-h2.sh`

    `./example1-query04-h2.sh`

    `./example1-query05-h2.sh`

## With MySQL
We expect you to have also a MySQL database installed on your computer or available for your use.

1. Download the SQL example file

    `wget https://raw.githubusercontent.com/oeg-upm/morph-rdb/master/morph-examples/examples-mysql/morph_example.sql`

2. Import the SQL file into your MySQL database

    `/opt/lampp/bin/mysql -uroot < morph_example.sql`
Note that "/opt/lampp/bin/mysql" must be replaced with the path to your mysql binary and "-uroot" must be replaced with your credentials (e.g., "-umyuser -p" or "-umyuser -pmypassword") 

3. Download the example file containing mapping, query, and properties files

    `wget https://github.com/oeg-upm/morph-rdb/releases/download/v3.7.8/examples-mysql.zip`

    `unzip examples-mysql.zip`

    `cd examples-mysql`

4. Edit the *.r2rml.properties files according to your database configuration

5. Run the example

    `./example1-batch-mysql.sh`

    `./example1-query01-mysql.sh`

    `./example1-query02-mysql.sh`

    `./example1-query03-mysql.sh`

    `./example1-query04-mysql.sh`

    `./example1-query05-mysql.sh`

# Running the set of W3C Direct Mapping Test Cases using the morph-RDB automatic mappings generator from a command line ==
The test cases that we are using in this case are the ones defined at: http://www.w3.org/TR/rdb2rdf-test-cases/

1. Download the latest morph-RDB R2RML mappings generator jar file and copy it to the lib folder. Make sure you remove all the older mapping generator jars

    `wget https://github.com/oeg-upm/morph-rdb/releases/download/v3.5.15/r2rml-mappings-generator-v1.1.6.jar`

    `mv r2rml-mappings-generator-*.jar lib/`

2. Download and unzip the test cases files

    `wget https://github.com/oeg-upm/morph-rdb/releases/download/v3.5.3/testcases.zip`

    `unzip testcases.zip`

3. import the database dump files (testcases/DXXX/dXXX.sql)

4. Run morph-RDB

    `cd testcases`

    `DirectGraphTC0000.bat` (if you are on Windows) or `./DirectGraphTC0000.sh` (if you are on Linux)