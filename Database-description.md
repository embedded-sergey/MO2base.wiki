The fishresp database device. There are four tables:
* br_test - dictionary of BR test values (yes, no, NA);
* filters - descriptions of available filters;
* js_cellcode - javascript for cell container;
* mmr_method – dictionary of MMR methods;
* publications – doi dictionary of links for publication;
* species – dictionary with fish names;
* measurements – table with measurement data;
* table_data - descriptions of table header.

The structure of the dictionary tables mmr_method, publications and species is typical and is shown in Figure 1.

![Figure 1 - The structure of typical dictionary tables](https://github.com/embedded-sergey/MO2base/blob/9866a867229ec73a67f2b47be0ee22fd64c60573/Database/Misc/dict.png)

Figure 1 - The structure of typical dictionary tables


The structure of the measurements table is shown in Figure 2.

![Figure 2 - The structure of measurements table](https://github.com/embedded-sergey/MO2base/blob/00d76034b3f531af5a54bdb9a89f87737f9f2771/Database/Misc/data.png)

Figure 2 - The structure of measurements table


The structure of the filters table is shown in Figure 3. This table contains names and filters written on SQL and JS. 

![Figure 3 - The structure of the filters table](https://github.com/embedded-sergey/MO2base/blob/9866a867229ec73a67f2b47be0ee22fd64c60573/Database/Misc/filters.png)

Figure 3 - The structure of the filters table


The structure of the js_cellcode table is shown in Figure 4. This table contains JS code to fill table cells.

![Figure 4 - The structure of the js_cellcode table](https://github.com/embedded-sergey/MO2base/blob/9866a867229ec73a67f2b47be0ee22fd64c60573/Database/Misc/js_cellcode.png)

Figure 4 - The structure of the js_cellcode table


The structure of the table_data table is shown in Figure 5. This table contains descriptions of table header and columns

![Figure 5 - The structure of the table_data table](https://github.com/embedded-sergey/MO2base/blob/9866a867229ec73a67f2b47be0ee22fd64c60573/Database/Misc/table_data.png)

Figure 5 - The structure of the table_data table


When updating indexes of keys in dictionary tables: automatic update by links in the data table.
When deleting an entry in the dictionary: action restricted - need update indexes first.
