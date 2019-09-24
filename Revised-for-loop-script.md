# Errors
After some troubleshooting, I realized the following errors in what we tried to do today in class
1. The data that we used was bad and most of the files were empty
1. Two of the files did not have the target field of "locus_tag"

To fix things, I have uploaded good data into the drive.  You can run the following commands and should be able to get the scripts to work.

### Download data
```{BASH}
wget https://github.com/stechtmann/BL4300-5300/raw/master/data/In_class/genbank_files.tar.gz
```

### Untar and unzip the data
```{BASH}
tar xvzf genbank_files.tar.gz 
```
### Change directory into the `genbank_files` directory
```{BASH}
cd genbank_files
```
### For loop
```{BASH}
for file in *.gbk
do 
     python ~/in_class_assignments/handling_sequence_data/genbank_to_fasta.py $file $file.fasta
done
```
This should give you `.fasta` files for every genbank file


