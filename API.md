## API

### [System](https://github.com/massimobernava/proteo/wiki/System)

Function | Client | Server
------------ | ------------- | -------------
[**console**(_string_)](https://github.com/massimobernava/proteo/wiki/System#console) | X | X
_number_ **clock**() | X | X
_boolean_ **fileExist**(_filepath_) | X | X 
**readFile**(_filepath_,_callback_) | X | X
**writeFile**(_filepath_,_data_) | X | X
_string_ **document**() | X | X
_table_ **dir**(_path_) | X | X
boolean **isdir**(_path_) | X |
_string_ **basename**(_path_) | X |
_node_ **getNode**(_id_) | X |
_name_ **getName**(_id_) | X |
**login**(_username_,_password_,_script_) | X |
_table_**loadConfig**() | X | TODO
**saveConfig**(_table_) | X | TODO
setConfig() | TODO | TODO
_platform_ **getPlatform**() | X |
**getUsers**() | | TODO
_timer_ **createTimer**(_millis_,_callback_) | X | X
**startTimer**(_timer_) | X | X
**stopTimer**(_timer_) | X | X
**system**(_cmd_) | X |
**reboot**() | | X
**sendmail**(_to_, _from_, _cc_, _subject_, _body_) | | X

### Network

Function | Client | Server
------------ | ------------- | -------------

### Gui

Function | Client | Server
------------ | ------------- | -------------
**newLabel**(_id_,_txt_,_font_,_font_size_,_font_color_,_back_color_,_align_,_x_,_y_,_w_,_h_) | X | 
**newTextField**(_id_,_txt_,_font_,_font_size_,_font_color_,_back_color_,_align_,_x_,_y_,_w_,_h_,_callback_) | X | 
**newCheckbox**(_id_,_mark_color_,_bsck_color_,_box_type_,_x_,_y_,_w_,_h_,_callback_) | X | 
**newButton**(_id_,_txt_,_font_,_font_size_,_font_color_,_back_color_,_border_size_,_border_color_,_rounded_,_x_,_y_,_w_,_h_,_callback_) | X | 
**newList**(_id_,_title_,_font_,_font_size_,_font_color_,_back_color_,_x_,_y_,_w_,_h_,_callback_) | X | 
**newListItem**(_id_,_txt_,_font_,_font_size_,_font_color_,_back_color_,_icon_name_,_icon_color_,_w_,_h_) | X | 
**newDropDown**(_id_,_txt_,_font_,_font_size_,_font_color_,_icon_name_,_icon_color_,_type_,_back_color_,_x_,_y_,_w_,_h_,_callback_) | X | 
**newDropDownItem**(_id_,_txt_,_font_,_font_size_,_font_color_,_back_color_,_icon_name_,_icon_color_,_w_,_h_) | X | 
**newForm**(_id_,_title_,_font_,_font_size_,_font_color_,_bar_color_,_back_color_,_bar_size_,_form_type_,_icon_name_,_icon_color_,_x_,_y_,_w_,_h_,_callback_) | X | 
**newContainer**() | TODO | 
**linkCheckbox**() | X | 
**setHidden**() | X | 
**setEnabled**() | X | 
**getText**() | X | 
**setText**() | X | 
**checkState**() | X | 
**setState**() | X | 
**emptyList**() | X | 
**addItem**() | X | 
**setColor**() | X | 
**infoComponent**() | X |
**setPosition**() | X |
**getValue**() | X |
**getId**() | X |

### Graphics

Function | Client | Server
------------ | ------------- | -------------

### OpenCV

Function | Client | Server
------------ | ------------- | -------------

### Enet

Function | Client | Server
------------ | ------------- | -------------

### ZMQ

Function | Client | Server
------------ | ------------- | -------------

### SQLite

Function | Client | Server
------------ | ------------- | -------------

### EJDB

Function | Client | Server
------------ | ------------- | -------------
