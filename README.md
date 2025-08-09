4. Mounted over directories
If a disk or partition is mounted over a directory containing data, that data becomes hidden but still takes space on the underlying FS.

Check:

bash
Copy
Edit
mount | grep <dir>
ls -al /path  # on the unmounted filesystem
