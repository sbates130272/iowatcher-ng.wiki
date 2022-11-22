# iowatcher-ng

## Approach

-   Read blktrace output through linux pipe - so reading from stdin - to
    translate messages to JSON from Go.
-   Be able to operate output of \`iowatcher-ng\` binary executable into
    Prometheus HTTP exporter. Prometheus will collect from this endpoint
    stats based on the generated JSON.

### Detailed algorithm

1.  Spawn [blktrace]{.underline} from shell and pipe output into
    \`iowatcher-ng\`.

2.  [iowatcher-ng]{.underline} will read input from **stdin** into
    memory following algorithm,[ this
    hyperlink](https://git.kernel.dk/cgit/blktrace/tree/blktrace_api.h).
    Given multiple \_\_~blkiotrace~\_\_ blocks like [this other
    hyperlink](ttps://www.spinics.net/lists/linux-btrace/msg00360.html).

3.  Prometheus will connect to [iowatcher-ng]{.underline} http endpoint
    and fetch metrics.

4.  Metrics will be like:
>
>      Name       Data type   Description
>      ---------- ----------- -----------------
>      sequence   u32         event number
>      time       u64         time in ns
>      sector     u64         disk offset
>      drive      char\[\]    inspected drive

### Limitations

Using this approach reading from [blktrace]{.underline} must be done one
device at a time. In my opinion, iowatcher-ng, in further releases
should be able to mount DebugFS and handle the block files itself
without help from blkparse. It can be used with [ioctl]{.underline}.

## Proposal

This all can be done in [Golang]{.underline}. Furthermore, overcoming
the v1 shortcomings can be also be done in Golang thanks to its
excellent C ABI compat, and reusing most of the code since the path is
**/sys/kernel/debug/\<blkdevice\>/block/\<action~type~\>**.