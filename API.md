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

### Gui

### Graphics

### OpenCV

### Enet

### ZMQ

### SQLite

### EJDB