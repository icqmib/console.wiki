## Owner
> `chown -R user:group /path/to/folder/`

## Watch log file in real time 
> `tail -f /path/to/log_file`

## Change the attribute

**For all**
> `chmod -R 0755 /path/to/folder`

**Only directory**

> `find /path/to/folder -type d -exec chmod 755 {} \;`

**Only files**

> `find /path/to/folder -type f -exec chmod 644 {} \;`