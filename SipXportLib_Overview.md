# sipXportLib Overview

# Contents
* [1 Overview](SipXportLib_Overview#Overview)
* [2 Containers](SipXportLib_Overview#Containers)
* [3 Containables](SipXportLib_Overview#Containables)
* [4 OS and File System](SipXportLib_Overview#OS_and_File_System)
* [5 Logging](SipXportLib_Overview#Logging)
* [6 Messages and Queues](SipXportLib_Overview#Messages_and_Queues)
* [7 Multi-Thread Utilities](SipXportLib_Overview#Multi-Thread_Utilities)
* [8 Regular Expression and Parsing](SipXportLib_Overview#Regular_Expression_and_Parsing)
* [9 Sockets](SipXportLib_Overview#Sockets)
* [10 Date, Time and Timers](SipXportLib_Overview#Date.2C_Time_and_Timers)
* [11 Tiny XML Parser](SipXportLib_Overview#Tiny_XML_Parser)

## Overview
The sipXportLib provides OS layer abstraction and utilities for the rest of the sipX libraries so that differences across OS platforms are isolated to the sipXportLib. The sipXportLib provides container and containable objects, queues, sockets, timers, threads, mutex and other common utilities used across other sipX libraries.

* [Class index](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/classes.html)
* [Class Hierarchy](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/hierarchy.html)

## Containers
* [OsNameDb](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_name_db.html) - name database hash map
* [UtlContainer](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_container.html) - abstract container
* [UtlDList](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_d_list.html) - doubly linked list
* [UtlDListIterator](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_d_list_iterator.html) - iterator for doubly linked list
* [UtlHashBag](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_hash_bag.html) - key value pairs allowing multiple values for single key
* [UtlHashBagIterator](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_hash_bag_iterator.html) - iterator for UtlHashBag
* [UtlHashMap](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_hash_map.html) key value pairs allowing only one value per key
* [UtlHashMapIterator](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_hash_map_iterator.html) - iterator for UtlHashMap
* [UtlIterator](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_iterator.html) - abstract container iterator
* [UtlList](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_list.html) - abstract list container
* [UtlListIterator](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_list_iterator.html) - abstract list iterator
* [UtlSList](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_s_list.html) - singly linked list
* [UtlSListIterator](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_s_list_iterator.html) - UtlSList iterator
* [UtlSortedList](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_sorted_list.html) - sorted list container
* [UtlSortedListIterator](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_sorted_list_iterator.html) - UtlSortedList iterator

## Containables
* [UtlBool](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_bool.html) - boolean
* [UtlContainable](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_containable.html) - abstract containable
* [UtlDateTime](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_date_time.html) - containable OsDateTime
* [UtlInt](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_int.html) - integer
* [UtlIntPtr](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_int_ptr.html) - pointer
* [UtlLongLong](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_long_long_int.html) - double integer
* [UtlString](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_string.html) - string
* [UtlVoidPtr](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_void_ptr.html) - pointer (void*)

## OS and File System

* [OsDir](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_dir_base.html) - file directory
* [OsEncryption](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_encryption.html) - Encryption utilities
* [OsFile](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_file_base.html) - file system file object
* [OsFileInfo](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_file_info_base.html) file properties
* [OsFileIterator](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_file_iterator_base.html) - utility to iterate through files
* [OsFileSystem](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_file_system.html) - file system object
* [OsPath](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_path_base.html) - file system path
* [OsProcess](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_process_base.html) - OS process, typically external to application
* [OsProcessIterator](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_process_iterator_base.html) - OS process iterator
* [OsProcessMgr](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_process_mgr.html) - OS process manager interface
* [OsSharedLibMgr](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_shared_lib_mgr_base.html) - shared library loader and entry point retriever
* [OsUtl](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_util.html) - misc. OS functions
* [Plugin](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_plugin.html) - shared library plugin framework
* [UtlRandom](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_random.html) - random number generator and seeding










































































































