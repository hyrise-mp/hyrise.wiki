## Setup
```
sudo apt install bison flex
```
add `define _END = "";` to all dialect templates (db2.tpl, netezza.tpl, oracle.tpl, sqlserver.tpl)
```
cd tpc-ds-tool-v2.10.1rc3/tools && make
```


## Generate about 1GB of TPC-DS data into directory generated_data
```
mkdir generated_data
./dsdgen -scale 1 -dir ../generated_data -terminate n -verbose
```


## Generate only query1 into file called query_0.sql
```
mkdir generated_queries
cd tools/
./dsqgen -template query1.tpl -directory ../query_templates -dialect netezza -scale 1 -output_dir ../generated_queries -verbose Y
```

## Generate all queries into file called query_0.sql
```
mkdir generated_queries
cd tools/
./dsqgen -input ../query_templates/templates.lst -directory ../query_templates -dialect netezza -scale 1 -output_dir ../generated_queries -verbose Y -qualify Y
```