Welcome to the "ETL for America" wiki!

### High-Level Resources (blog posts, articles)
- ["ETL for America"](http://daguar.github.io/2014/03/17/etl-for-america/) (blog post from [@daguar](https://github.com/daguar) at Code for America)
- [Data plumbers, or "opening your data: have you checked your pipes?"](http://sunlightfoundation.com/blog/2014/03/21/data-plumbers/) (blog post from [@boblannon](https://github.com/boblannon) at the Sunlight Foundation/Labs)
- ["Data integration cheat sheet"](http://support.socrata.com/entries/27415567-Data-Integration-Cheat-Sheet-Options-for-publishing-data-to-Socrata-) from Socrata (comparison of different ETL strategies)
- [Webinar: "Introduction to integration"](http://support.socrata.com/entries/24978167-Now-Available-Video-Replay-From-July-25th-2013-Introduction-to-Integration) 

### Tools

#### ETL Frameworks/GUIs
- [Kettle Pentaho](http://community.pentaho.com/projects/data-integration/) (open source ETL software)
 - City of Chicago's [Kettle framework](https://github.com/Chicago/open-data-etl-utility-kit)
 - ["Hello World" tutorial](http://wiki.pentaho.com/display/EAI/03.+Hello+World+Example#How does it work?)
- [Knime](http://www.knime.org/) (open source ETL)
- [Safe FME](http://www.safe.com/) (proprietary, paid ETL; used in GIS world)
- [Talend Open Studio for Data Integration](http://www.talend.com/resource/etl.html) (open source ETL)
- [Pupa.rb](https://github.com/opennorth/pupa-ruby) (open source Ruby data scraping framework, by/for civic hackers)

#### Command Line Tools
- [csvkit](http://csvkit.readthedocs.org/en/latest/): a suite of utilities for converting to and working with CSV, the king of tabular file formats
- [Reconcile-csv](http://okfnlabs.org/reconcile-csv/): joins datasets with fuzzy matching.
- [csvdedupe](https://github.com/datamade/csvdedupe): command line tool for deduplicating datasets, i.e. finding records that refer to the same thing ("John Locke" and "Johnny Locke")
- [ddl-generator](https://github.com/catherinedevlin/ddl-generator): generates DDL SQL (and optionally inserts) to move CSV, JSON, XML, etc. into relational databases
- [xsv](https://github.com/BurntSushi/xsv) has less features than csvkit above, but can work with much larger CSV files!

#### Other Tools
- [OpenRefine](http://openrefine.org/) (formerly Google Refine, GUI for doing data cleaning/transformations)
 - Tutorial: ["How a Table Becomes a Data Set: OpenRefine"](http://digital.cityofchicago.org/index.php/how-a-table-becomes-a-dataset-openrefine/) from [ChicagoDigital](http://digital.cityofchicago.org/)
- [Data pipes](http://okfnlabs.org/blog/2013/12/05/view-csv-with-data-pipes.html): provides fast (pre) viewing of CSV files in your browser (and you can share the result by just copying a URL)
- [Socrata DataSync](https://github.com/socrata/datasync/): open source small Java app for scheduling uploads to Socrata
 - [Basic job tutorial](http://support.socrata.com/entries/24241271-Setting-up-a-basic-DataSync-job)
- Windows Task Scheduler
- [Vagrant](http://vagrantup.com/)
 - For easily running Linux/Unix on a Windows computer
 - Dave's steps for getting it set up: https://github.com/daguar/netfile-etl/issues/2
- [If This Then That](https://ifttt.com/)
 - Pipe data from one service to another, no coding needed
