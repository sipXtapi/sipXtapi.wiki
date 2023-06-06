# sipXportLib Overview

# Contents
* [1 Overview](SipXportLib_Overview#Overview)
* [2 Containers](SipXportLib_Overview#Containers)
* [3 Containables](SipXportLib_Overview#Containables)
* [4 OS and File System](SipXportLib_Overview#OS-and-File-System)
* [5 Logging](SipXportLib_Overview#Logging)
* [6 Messages and Queues](SipXportLib_Overview#Messages-and-Queues)
* [7 Multi-Thread Utilities](SipXportLib_Overview#Multi-Thread-Utilities)
* [8 Regular Expression and Parsing](SipXportLib_Overview#Regular-Expression-and-Parsing)
* [9 Sockets](SipXportLib_Overview#Sockets)
* [10 Date, Time and Timers](SipXportLib_Overview#Date.2C_Time-and-Timers)
* [11 Tiny XML Parser](SipXportLib_Overview#Tiny-XML-Parser)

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

## Logging
* [OsStackTraceLogger](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_stack_trace_logger.html) - logging utility to log starting and entering of scope, usually for a method
* [OsSysLog](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_sys_log.html) - syslog like system logging
* [UtlHistogram](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_histogram.html) - keeps histogram of data

## Messages and Queues

* [OsIntPtrMsg](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_int_ptr_msg.html) - message containing a pointer
* [OsMsg](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_msg.html) - message base class
* [OsMsgDispatcher](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_msg_dispatcher.html) - message dispatcher and queue
* [OsMsgPool](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_msg_pool.html) pool used to minimize allocs & frees of messages
* [OsMsgQ](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_msg_q_base.html) - message queue
* [OsPtrMsg](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_ptr_msg.html) - pointer message (void*)
* [OsRpcMsg](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_rpc_msg.html)

## Multi-Thread Utilities

* [OsBSem](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_b_sem_base.html) - Binary Semaphore
* [OsCallback](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_callback.html) - Notification used to invoke callback
* [OsEvent](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_event.html) - Notification used to signal between threads
* [OsLock](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_lock.html) - thread lock
* [OsMutex](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_mutex_base.html) - mutex
* [OsNotification](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_notification.html) - abstract class for cross thread signaling
* [OsQueuedEvent](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_queued_event.html) - Notification resulting in a message getting queued
* [OsReadLock](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_read_lock.html) - read lock, allow multiple reads
* [OsRWMutex](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_r_w_mutex_shared.html) - read/write mutex
* [OsServerTask](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_server_task.html) - task with message queue and abstract handleMessage method
* [OsSync](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_sync_base.html) - base implementation for synchronization objects
* [OsTask](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_task_base.html) - thread class with abstract run method
* [OsWriteLock](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_write_lock.html) - single write lock

## Regular Expression and Parsing
* [RegEx](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_reg_ex.html) - regular expressions
* [Crc32](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_crc32.html) - CRC hash calculator
* [UtlNameValueTokenizer](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_name_value_tokenizer.html) - name value pair tokenizer/parser
* [UtlTokenizer](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_tokenizer.html) - string tokenizer/parser

## Sockets

* [OsDatagramSocket](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_datagram_socket.html) - UDP socket
* [OsMulticastSocket](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_multicast_socket.html) - multicast socket
* [OsNatAgentTask](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_nat_agent_task.html) - NAT (STUN & TURN) client/server task
* [OsNatConnectionSocket](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_nat_connection_socket.html) - STUN and/or TURN enabled TCP client socket
* [OsNatDatagramSocket](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_nat_datagram_socket.html) - STUN and/or TURN enabled UDP socket
* [OsNatServerSocket](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_nat_server_socket.html) - STUN and/or TURN enabled TCP server socket
* [OsServerSocket](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_server_socket.html) - TCP server socket
* [OsSocket](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_socket.html) abastract base class for sockets
* [StunMessage](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_stun_message.html) - STUN Message
* [TurnMessage](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_turn_message.html) - TURN Message
* [UtlCryptoKey](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_crypto_key.html) - Abstract crypto key used with SSL/TLS and encryption
* [UtlCryptoKeyRsa](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_crypto_key_rsa.html) - RSA crypto key
* [UtlCryptoKeySym](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_utl_crypto_key_sym.html) - Symmetric crypto key

## Date, Time and Timers

* [OsDateTime](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_date_time_base.html) - date and time container
* [OsTime](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_time.html) - time container
* [OsTimeLog](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_time_log.html) - time snap shot logger
* [OsTimer](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_os_timer.html) - timer

## Tiny XML Parser

* [TiXmlBase](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_ti_xml_base.html) Tiny XML base node class
* [TiXmlDocument](http://sipx-build.sipez.com:8082/sipX/sipXportLib/doc/sipxportlib/class_ti_xml_document.html) - Tiny XML document




































































































