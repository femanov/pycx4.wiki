cdaclient - is a part of CX and first tool to check something with CX.

```
% cdaclient -h
Usage: cdaclient [OPTIONS] {COMMANDS}

COMMAND is either CHANNEL name (read) or CHANNEL=VALUE (write)

Options:
  -1          -- do NOT expand {} and <> in channel names
  -b BASEREF
  -f FILENAME -- read list of channels from FILENAME (one per line)
  -m          -- monitor mode (run infinitely)
  -o OUTFILE  -- send output to OUTFILE
  -r          -- print relative channel names
  -T DURATION -- how many seconds to run (time limit)
  -h  show this help
```
