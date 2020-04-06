This site describes the internal process of generating bills.

The project consists of four source files.

#### `core.clj`

The core file handles the greater aspects.
First of all, it loads the configuration and database file and also
processes the program arguments. The main procedure loads the input files,
generates the billing information and creates the output files in the chosen format.

#### `input.clj`

The input files are either in the dBASE `.dbf` or CSV `.csv` file format.
Since the matching of call operates on strings utf8 files for CSV input files
are required. At the moment, the columns of the input files are fixed for
dBASE and CSV file. 
For the CSV file, the headline is 

    Datum und Zeit;Rufnummer;Gewählte Nummer;Tarif;Dauer;Betrag

and for the dBASE file 

    KNQ,C,3	STORT,C,6	NEBENST,C,16	DATUM,C,8	UHRZEIT,C,6	DAUER,N,8,0	EINH,N,7,0 ZIELNR,C,16	ZIELNAME,C,20	PREIS,N,12,4	WKZ,C,3	ZONE,C,2	TZONE,C,20	RSL,C,3	DKZ,C,1	ID_CPE,C,15

The format gets converted into an internal representation. The following example gives
an idea of the conversion from the dBASE format into the internal format. As one can see,
The last four digits of target numbers are replaced with `*`. 

    {:con-point (:NEBENST record)
     :tzone (:ZONE record)
     :duration (:DAUER record)
     :target-number (str (subs (:ZIELNR record) 0 (- (count (:ZIELNR record)) 4)) "****")
     :date (.parse (java.text.SimpleDateFormat. "yyyyMMdd HHmmssZ") date)}

The `con-point` holds the information about the calling number. 
The `tzone` is the representation of the zone information which is used to calculate the
appropriate fees for a call. The `duration`, `target-number` and `date` should be self-explanatory.

#### `billing.clj`

The bill generation takes the database and all the calls as a giant list of hashmaps
and generates a billing template. 

    {:billing-date "02-2020",
     :billing-number "200",
     :billing-name "example_GmbH-200",
     :billing-fees 45.654583333333335,
     :customer
     {:name "example GmbH",
      :customer 102100,
      :street "Example Street. 20a",
      :town "16761 Some Town"},
     :connection-points [{:point {:num 1255, :name "Basic Fees", :fees 9}, :calls (), :fees 0}],
     :billing-pos "00"}

As one can see, the structure is straight forward. The `connection-points` are for every connection
point associated with the customer the calls done from this point. Not all labels are used by some
template.

#### `template.clj`

The templating process takes the generated bills as input and provides at the moment two different
methods to create output files. The first one is a plain CSV file for every bill which lists the
calls done for every connection point. The second one is a bit more complicated. The PDF generation
uses `pdflatex` in combination with a `main.tex` template files. Internally a Tex file for the
complete overview of all connection points and a detailed Tex file with lists for all the calls
of the connection points is generated. These shall be linked in the `main.tex` file. The procedure
creates a temp folder and copies the Tex files and related files into the folder and runs Latex twice.
The resulting PDF is copied back with the `billing-name`.

#### Extending the system

To integrate new input formats, add the parsing code into the `input.clj` and assign the format
in the input reading function in the core file. To provide a new output format, write the
formating code into the `template.clj` and assign the generation method in the
writing function in the core file.
 