# Overview
Ardb already implemented most Redis commands. For some reason, some commands can not be implemented now, and a few new commands introduced in ardb. There are also some commands that have different syntax & semantics in Ardb. The floowing would list all changes in ardb.

# Unsupported commands
* DUMP - would be implemented in future version
* MIGRATE - would be implemented in future version
* OBJECT - would be implemented in future version
* RANDOMKEY  - **It's too expensive to locate a random key in a tree-like structure**
* RESTORE    - would be implemented in future version
* BLPOP/BRPOP - would be implemented in future version
* SRANDMEMBER - **It's too expensive to locate a random key in a tree-like structure**
* AUTH - would be implemented in future version
* CONFIG RESETSTAT - would be implemented in future version
* DEBUG - would be implemented in future version
* MONITOR - would be implemented in future version

# New Commands
##### ZPop/ZRPop - Used to pop specified number keys from top/bottom elements in a zset
  * Syntax： ZPOP/ZRPOP key [num]
  * Return value: Bulk reply: the removed element, or nil when key does not exist
  * Example

                redis> ZADD myzset 1 "one"
                (integer) 1
                redis> ZADD myzset 2 "two"
                (integer) 1
                redis>  ZPOP myzset 
                1) "one"
                redis>  ZPOP myzset 2
                1) "one"
                2) "two"
##### SUnionCount － Used to count the unsion result number for sets.
  * Syntax： SUNIONCOUNT key [key ...]
  * Return value: Integer reply: the size of the result set, or 0 if key does not exist.
  * Example
  
  		redis> sunioncount myset myset1
  		(integer) 2
##### SInterCount - Used to count the inter result number for sets.
  * Syntax： SINTERCOUNT key [key ...]
  * Return value: Integer reply: the size of the result set, or 0 if key does not exist.
  * Example
  
  		redis> sintercount myset myset1
  		(integer) 2
##### SDiffCount - Used to count the diff result number for sets.
  * Syntax： SDIFFCOUNT key [key ...]
  * Return value: Integer reply: the size of the result set, or 0 if key does not exist.
  * Example
  
  		redis> sdiffcount myset myset1
  		(integer) 2
##### BitOPCount - Used to count the number of bits for bitset operation result.
  - Syntax： BITOPCOUNT operation key [key ...]
  - Return value: Integer reply:The size of the bitsets opetaion result.
  - Example
  
  		redis> BITOPCOUNT AND  key1 key2
  		(integer) 20
##### Srange/SRevRange - Used to return elements of the set stored at key.
  * Syntax： SRANGE/SREVRANGE key [limit num] [from start]
  * Return value: Bulk reply: the elements in set
  * Example
  
                redis> smembers myset
                1) "a"
                2) "b"
                3) "c"
                redis> srange myset limit 2 from a
                1) "b"
                2) "c"
                redis> srevrange myset limit 2 from c
                1) "b"
                2) "a"
##### HRange/HRevRange - Used to return elements of the hash stored at key.
  * Syntax： HRange/HRevRange key [limit num] [from start]
  * Return value: Bulk reply: the elements in hash
  * Example
  
                redis> hgetall myhash
                1) "f1"
                2) "0"
                3) "f2"
                4) "10"
                5) "f3"
                6) "11"
                7) "f4"
                8) "10"
                9) "f5"
                10) "10"
                redis> hrange myhash limit 1
                1) "f1"
                2) "0"
                redis> hrange myhash limit 1 from f3
                1) "f4"
                2) "10"
##### KeysCount - Can count matched keys number for specified pattern.
  * Syntax： KeysCount pattern 
  * Return value: Integer reply:The number of matched keys.
  * Example
  
                redis> keyscount * 
                (integer) 20
##### CompactDB - Used to compact disk store(only work for LevlDB engine), the range is current selected DB
  * Syntax： COMPACTDB
  * Return value: Status code reply
  * Example
  
  		redis> SELECT 1
  		OK
  		redis> COMAPCTDB
  		OK 
##### CompactAll - Used to compact disk store(only work for LevlDB engine) for all range.
  * Syntax： COMPACTALL
  * Return value: Status code reply
  * Example
  
  		redis> COMAPCTALL
  		OK   		
##### Import - Use to import data from backup data file, it no path specified, use <ARDB_BACKUP_DIR>/dump.ardb as the import data file
  * Syntax： IMPORT [DUMP file path]
  * Return value: Status code reply
  * Example
  
  		redis> import
  		OK 
  		redis> import /tmp/data/dump.ardb
  		OK 
##### \_\_SET\_\_/\_\_DEL\_\_ - Only used in replication between ardb, can not used at client.
##### PSYNC2  -  Only used in replication between ardb, can not used at client.
##### Table commands - Refer [Table In Ardb](wiki/Table-In-Ardb)


# Redefined Commands
##### KEYS - Can match keys from specified start key with limit.
  * Syntax： KEYS pattern [LIMIT num] [FROM type start]
  * Return value: Multi-bulk reply: list of keys matching pattern, if last element is an array element, which would contain two element: first is the last key's type, second is the last key.
  * Example
  
                redis> keys *  from string key:000000105225 limit 5 
                1) "key:000000105226"
                2) "key:000000105227"
                3) "key:000000105228"
                4) "key:000000105229"
                5) "key:000000105230"
                6) 1) "string"
                   2) "key:000000105230" 
##### ZADD - Can limit max zsst size, it would pop min elements in zset if the size exceed specified maxsize limit. 
  * Syntax： ZADD key score member [score member ...] [LIMIT maxsize]
  * Return value: Integer reply or Multi-bulk reply. It max size limit specified, would return poped elements value
  * Example
  
        redis> zrange myzset 0 -1
        1) "a"
        2) "b"
        3) "c"
        redis> zadd myzset 4 d limit 3
        1) "a"
        
 ##### SAVE/BGSAVE
   * SAVE/BGSAVE  dump a backup data file at <ARDB_BACKUP_DIR>
   * The dump file has different data format from redis dump file.
  