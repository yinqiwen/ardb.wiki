# Overview
Ardb already implemented most Redis commands. For some reason, some commands can not be implemented now, and a few new commands introduced in ardb. There are also some commands that have different syntax & semantics in Ardb. The floowing would list all changes in ardb.

# Unsupported commands(Compared with Redis 2.8.7)
* DUMP - would be implemented in future version
* MIGRATE - would be implemented in future version
* OBJECT - would be implemented in future version
* RESTORE - would be implemented in future version
* CONFIG RESETSTAT - would be implemented in future version
* DEBUG - would be implemented in future version
* MONITOR - would be implemented in future version
* PUBSUB - would be implemented in future version
* BITPOS - would be implemented in future version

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
##### GeoAdd  - Add one pair of coordinates to a sorted set as spatial index data
  * Syntax： GeoAdd WGS84|MERCATOR x y value
  * Return value: Status code reply
  * Example
  
  		redis> GeoAdd allpoi WGS84 77.1 45.2  point0
  		OK 
##### GeoSearch - Return nearby values by given location and radius
  * Syntax： 
       

         GEOSEARCH key MERCATOR|WGS84 x y  <GeoSearchOptions> 
         GEOSEARCH key MEMBER m            <GeoSearchOptions>
         <GeoSearchOptions> = [IN N m0 m1 ..] RADIUS r
                             [ASC|DESC] [WITHCOORDINATES] [WITHDISTANCES]
                             [GET pattern [GET pattern ...]]
                             [INCLUDE key_pattern value_pattern [INCLUDE key_pattern value_pattern ...]]
                             [EXCLUDE key_pattern value_pattern [EXCLUDE key_pattern value_pattern ...]]
                             [LIMIT offset count]
         For 'GET pattern' in GEOSEARCH, it's processed the same as 'sort' command (Use same C++ function).
         For 'INCLUDE/EXCLUDE key_pattern value_pattern' in GEOSEARCH, the 'key_pattern' is processed like 'pattern' in 'GET pattern', and the 'value_pattern' is a regular expression which match the real value returns by 'key_pattern'.
  * Return value: Array reply, list of elements in the specified range (and optional values).
  * Example
  
                redis> GeoSearch allpoi WGS84 77.1 45.2 radius 1000 WITHDISTANCES GET poi:*->name
                1) "location0"
                2) "98.608385546"
                3) "name0"
                4) "location1"
                5) "94.216516598"
                7) "name1"

# Redefined Commands
##### KEYS - Can match keys from specified start key with limit.
  * Syntax： KEYS pattern [LIMIT num] [FROM start]
  * Return value: Multi-bulk reply: list of keys matching pattern
  * Example
  
                redis> keys * from key:000000105225 limit 5 
                1) "key:000000105226"
                2) "key:000000105227"
                3) "key:000000105228"
                4) "key:000000105229"
                5) "key:000000105230"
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

 ##### DBSIZE
   * Return the disk space usage of the data dir


  