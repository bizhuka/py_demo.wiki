## Prerequisites

### You have to install all 3 libraries first

* https://github.com/bizhuka/eui

* https://github.com/bizhuka/xtt

* https://github.com/bizhuka/aqo

### Then 
* SE38 -> **ZR_PY000_DEMO** -> F8

Press yes

![](src/prog_start_0.png)

* tr. **ZAQO_EDITOR_OLD**

And select this file 
https://raw.githubusercontent.com/wiki/bizhuka/py_demo/src/py_demo.aqob

![](src/import_opt.png)

### You are ready!
tr. **Z_PY000_DEMO**

Reading option is very simple just specify the **package** and the **option id** 
```abap
    " Read option " @see -> SE38 - > ZAQO_TESTER (or https://github.com/bizhuka/aqo/wiki)
    TRY.
        zcl_aqo_option=>create(
            iv_package_id = '$TMP'    " Package    "#EC NOTEXT
            iv_option_id  = 'PY_DEMO' " For report "#EC NOTEXT
            ir_data       = REF #( ms_option )
            " iv_repair     = abap_true
          ).
      CATCH zcx_aqo_exception INTO DATA(lo_error).
        MESSAGE lo_error TYPE 'S' DISPLAY LIKE 'E'.
        RETURN.
    ENDTRY.
```
where **ms_option** is simple structure
```abap
  " App options
  BEGIN OF ts_option,
    " ALV columns description
    t_column_opt TYPE STANDARD TABLE OF ts_column_opt WITH DEFAULT KEY,

    " Read locked IT ?
    p_locked     TYPE p0001-sprps,

    " for report debuging
    t_debug_usr  TYPE RANGE OF syuname,

    " E-mail
    body    TYPE string,
    subject TYPE text50,
  END OF ts_option,
```

**t_column_opt** is the main option which describes each column in ALV & Excel

![](src/aqo_old_table.png)

---

#### Class ZCL_EUI_ALV

is based on **CL_GUI_ALV_GRID** and all parameters is well known for you\
and handlers are set in **lo_alv->show( )** method

![](src/alv_1.png)

for drilldown to RT-BETRG sum you can simply create another instance of ZCL_EUI_ALV\
no trouble with screen just call **lo_alv->popup( )** method

```abap
      " Create new ALV
      DATA(lo_alv) = NEW zcl_eui_alv(
       ir_table       = REF #( lt_rt )

       it_filter      = lt_filter

       it_mod_catalog = VALUE #( ( fieldname = 'BETRG' col_pos = 8 do_sum = abap_true ) )

       is_layout      = VALUE #(
          grid_title = |{ <lv_pernr> } - { <ls_column_opt>-name } ({ <ls_column_opt>-text })|
          smalltitle = abap_true )

       it_sort        = VALUE #(
         ( fieldname = 'LGART' subtot = abap_true expa = abap_true ) ) ).

      " As popup
      lo_alv->popup( ).

      " show ALV
      lo_alv->show( ).
```
---

#### Class ZCL_XTT

Just create an instance of ZCL_XTT\
then **merge** with data\
then you can **download** or **show** excel inplace

For more information please follow the link https://github.com/bizhuka/xtt/wiki

```abap
    DATA(lo_xtt) = NEW zcl_xtt_excel_xlsx( ... ).
...
    " Prepare data
    DATA(ls_report) = VALUE ts_report(
       " Info about period   " TODO fill scr_info
       begda = pn-begda
       endda = pn-begda

       " Main data as a tree
       t     = zcl_xtt_replace_block=>tree_create(
          it_table  = mr_alv
          iv_fields = 'WERKS;BTRTL' )

       " Pivot table data
       p  = mr_alv ).

    " Add data
    lo_xtt->merge( iv_block_name = 'R' is_block = ls_report ).

    " Download each file
    lo_xtt->show( ).
```