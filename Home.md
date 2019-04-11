# Current trouble
1. Moving fresh log to centralized server make bigger disk cost and not in time to check new log content.
2. We need get fresh log.

# What is DistributedFileSearch
1. Distributed search in all App instances.
2. Any App instance is client and server.
   Server provide search local log file by key and return 
   Client send search command to all other servers

# How to use?
1. Put NetFileSearch.jar in classpath
2. Configure file:`
{
	"IP":"127.0.0.1,1.11.44.11",
	"port":2000,
	"filePaths":["/s","/a"]
}
3. code:`
NetFileSearch.init(); //call once
NetFileSearch.search("3-keyWord"); //3 means return previous 3 and after 3 line when keyWord matched, and surround with -->keyWord<--
NetFileSearch.search("list"); // list our all files
`