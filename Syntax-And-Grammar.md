Keywords
===

* solution
* cproj
* csproj, reserved
* rustproj, reserved
* javaproj, reserved
* impclib
* import
* config, reserved

Solution Built-in Variables
===

* root_dir
* build_dir
* int_dir
* target_os
* target_arch
* target_config

Project Built-in Variables
===

* type, string
* srcs, string list
* inc_dirs, string list
* defines, string list
* private, scope
* on_init, function
* on_prebuild, function
* on_postbuild, function
* depends, string list

Built-in Functions
===

* echo(str)
* zip
* unzip
* download
* download_and_extract
* execute
* git_clone
* file_to_bytes
* minver_req
* list_files(file_patterns : strlist, except_list : strlist)