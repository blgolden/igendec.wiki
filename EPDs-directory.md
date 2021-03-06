The directory path pointed to by the web.go's `-d, --bull-database` argument may contain many directories, each one containing files that describe and hold a list of animals (bulls or females) that indexes can be created for and downloaded as csv files.  Each directory should be named something meaningful about the source of the data set. For example, if the directory contains bulls from, say, the University of Nebraska's 2020 Simmental bull sale, then a sensible name might be `UNLASA2020Bulls`.

Each directory must contain three files to describe it's data set, a csv, `README`, and `comp.fn.pairs.hjson`.

# Csv file of animals
This file is a comma separated list of animal information where each row contains data for one unique animal and the fields are data values, including the corresponding animal's EPDs.  It must include a field (usually first) that is a unique animal identification field.  Other data such as name, sire name, sex, etc. can be included.  But to be meaningful, fields with EPDs sufficient to build a sensible index must be included. 

The first row of the file must be a comma separated header record naming each field.  These field names should be easily interpretable by a user. The fields cannot contain white spaces or special escape characters.

This file can have any valid unix name but must end with the `.csv` suffix.

# comp_fn_pairs.hjson
This file contains the [hjson](https://hjson.github.io/) that associates the fields in the csv file to the EPDs used in the index created by iGenDec.  In addition, it contains information on the other fields in the csv. For example,

<pre>
[
        {
                name:ASA_Nbr
                header:ASA_Nbr
                comment: ASA Registration
                select:false
        }
        {
                name:ID
                header:Tattoo
                comment:Tattoo
                select:true
        }
        {
                name:Name
                header:Name
                comment:Animals name
                select:false
        }
...
        {
                name:"WW,D"
                header:W_Wt_Epd
                comment:Weaning direct EPD
                select:false
        }
        {
                name:"YW,D"
                header:Y_Wt_Epd
                comment:Yearling weight EPD
                select:false
        }
...
]

</pre>
When a field corresponds to an EPD recognized by iGenDec then the `name:(string)` key:value pair must be in double quotes and correspond to a [valid iGenDec genetic component keyword.](Master-hjson-file-parameters#components) In the above example, yearling weight EPD is named 'Y_Wt_Epd' in the header of the csv file, and the 'name:"YW,D" key:value pair indicates that field is the yearling weight EPD to iGenDec. 

These entries can be in any order and do not have to correspond to the order in the csv file.

In the above example the `select:(bool)` key:value pairs indicate if the field should be displayed in the output by default.

One field should use the iGenDec keyword of 'ID' and have `select:true` to indicate this field is the primary animal identification. For an example, see the 'Tattoo' field in the above.

# README
This file should contain a short description of the data set.  Also, it should include any contact information of the supplier of the data. 
