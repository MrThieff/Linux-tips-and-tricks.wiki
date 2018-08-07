SinceDB format: 4 fields ([source](https://groups.google.com/forum/#!msg/logstash-users/uFkvicW7i3A/x-WABrwwXWQJ)):

* inode
* major device number
* minor device number
* byte offset

[StackOverflow](https://stackoverflow.com/questions/27985012/understanding-sincedb-files-from-logstash-file-input)


Get file path by inode:
`debugfs -R 'ncheck 526713' /dev/vda1`


Get file paths by iNode (from sinceDB file):
`#!/bin/bash`
`SOURCE=`
`while IFS='' read -r line || [[ -n "$line" ]]; do`
`#    echo "Text read from file: $line"`
    `INODE=$(echo "$line" | cut -d' ' -f 1)`
    `FILE=$(debugfs -R "ncheck $INODE" $SOURCE /dev/vda1 >&1 2>/dev/null | grep $INODE)`
    `echo "$INODE: $FILE"`
`done < ""`