In this page we provide some information that should be useful for users who want to install and make use of morph-RDB from a linux command line.
 
# Installing morph-RDB

In order to install morph-RDB in your computer, you must follow the following set of instructions:

1. Clone the morph-RDB repository

    `git clone https://github.com/oeg-upm/morph-rdb.git`
2. Package the project using maven

   `cd morph-rdb`

    `mvn clean package`

    `cp morph-rdb-dist/target/morph-rdb-dist-3.9.14.jar morph-examples/morph-rdb.jar` (from Linux)

    `copy morph-rdb-dist\target\morph-rdb-dist-3.9.14.jar morph-examples\morph-rdb.jar` (from Windows)

# Running a set of predefined R2RML mapping examples from the command line
The examples are based on the paper: http://users.dcc.uchile.cl/~cgutierr/papers/tods09.pdf (page 16.7).

## With CSV Files
1. Go to the CSV example directory

    `cd morph-examples/examples-csv/`
2. Run the example

    `./example1-batch-csv.sh`

    `./example1-query01-csv.sh`
    
    `./example1-query02-csv.sh`

    `./example1-query03-csv.sh`

    `./example1-query04-csv.sh`

    `./example1-query05-csv.sh`

## With H2
1. Go to the H2 example directory

    `cd morph-examples/examples-h2`
2. Run the example

    `./example1-batch-h2.sh`

    `./example1-query01-h2.sh`

    `./example1-query02-h2.sh`

    `./example1-query03-h2.sh`

    `./example1-query04-h2.sh`

    `./example1-query05-h2.sh`

# With MySQL
We expect you to have also a MySQL database installed on your computer or available for your use.

1. Download the SQL example file

    `wget https://raw.githubusercontent.com/oeg-upm/morph-rdb/master/morph-examples/examples-mysql/morph_example.sql`

2.Import the SQL file into your MySQL database

    `/opt/lampp/bin/mysql -uroot < morph_example.sql`
Note that "/opt/lampp/bin/mysql" must be replaced with the path to your mysql binary and "-uroot" must be replaced with your credentials (e.g., "-umyuser -p" or "-umyuser -pmypassword") 

3. Go to the mysql example directory

    `cd morph-examples/examples-mysql`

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

    `mv r2rml-mappings-generator-*.jar morph-examples/lib/`

2. Go to the testcases directory

    `cd morph-examples/testcases-mysql` or `cd morph-examples/testcases-postgresql` or `cd morph-examples/testcases-oracle`

3. import the database dump files (testcases/DXXX/dXXX.sql)

4. Run morph-RDB

    `./DirectGraphTC0000.sh`