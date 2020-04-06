To keep the initial README short this page provides a detailed description
on how to use this project for telecommunication billing.

### Dependencies

The goal of the project is to aggregate telecommunication data, assign them to
customers and create billings in the PDF format or others.
For this `pdflatex` is assumed in the `PATH` as well as a current java runtime.

### Installation

Either clone this repository or download the precompiled jar file from `https://github.com/santifa/telco-billing`.
The following files are needed to get either working (the names can vary):
* `conf.cnf` - The basic configuration of the software and the billing generation
* `customer.db` - An EDN file where all customers and their connection points are listed

### Usage

If you downloaded the jar file just run it with the appropriate configuration file
and customer database. See [internals](https://github.com/santifa/telco-billing/wiki/Internals)
for further information on the configuration, database and template files.
The program accepts multiple input files in PlusNet dBase and
Versatel CSV format. Notice that Versatel generates non-utf8 CSV files which shall
be converted into utf8 to be usable.

    $ java -jar telco-billing-0.1.0-standalone.jar <file1> <file2> ....
    $ java -jar telco-billing-0.1.0-standalone.jar -c conf.cnf -d customers.db \
        versatel-f1.csv plusnet-f1.dbf

If you cloned the repository run `lein uberjar` to build the project into a single jar file
and follow the steps above. Since this is a Clojure project you can always run `lein repl`
and start hacking the process by yourself.

### Options

The following options are accepted by the program. 

    -h, --help                             - Show help
    -o, --output PATH [out]                - Set output directory
    -d, --db PATH [resources/customer.db]  - Set the customer database
    -c, --config PATH [resources/conf.cnf] - Set the configuration file
    -g, --generate PROCEDURE [latex]       - Set the output format

The default database and config files are not usable since they're only dummy files. 
The output path gets created if it doesn't exist.