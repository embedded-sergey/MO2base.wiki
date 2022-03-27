The fishresp database device. There are four tables:
* mmr_method – dictionary of MMR methods;
* publications – doi dictionary of links for publication;
* species – dictionary with fish names;
* data – table with measurement data.

The structure of the dictionary tables mmr_method, publications and species is typical and is shown in Figure 1.

![Figure 1 - The structure of typical dictionary tables](https://github.com/embedded-sergey/MO2base/blob/f1eb82bf53a6099ccdf99b6f19421b3d1842944f/Database/Misc/dict.png)

Figure 1 - The structure of typical dictionary tables


The structure of the data table is shown in Figure 2.

![Figure 2 - The structure of data table](https://github.com/embedded-sergey/MO2base/blob/f1eb82bf53a6099ccdf99b6f19421b3d1842944f/Database/Misc/data.png)

Figure 2 - The structure of data table

When updating indexes of keys in dictionary tables: automatic update by links in the data table.
When deleting an entry in the dictionary: in the data table - replacing fields using the index of the deleted entry from the corresponding table with NULL.
