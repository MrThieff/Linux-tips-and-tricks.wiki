SinceDB format: 4 fields ([source](https://groups.google.com/forum/#!msg/logstash-users/uFkvicW7i3A/x-WABrwwXWQJ)):

* inode
* major device number
* minor device number
* byte offset

[StackOverflow](https://stackoverflow.com/questions/27985012/understanding-sincedb-files-from-logstash-file-input)


Get file path by inode:
`debugfs -R 'ncheck 526713' /dev/vda1`


Get file paths by iNode (from sinceDB file): https://github.com/MrThieff/Linux-tips-and-tricks/blob/master/get-filepaths-from-since-db.sh
