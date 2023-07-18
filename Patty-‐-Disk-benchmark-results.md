After running the Bonnie++ utility on the `/mnt/data` disk of Patty with its default settings, these are the benchmarking results that are produced:

```
Version  2.00       ------Sequential Output------ --Sequential Input- --Random-
                    -Per Chr- --Block-- -Rewrite- -Per Chr- --Block-- --Seeks--
Name:Size etc        /sec %CP  /sec %CP  /sec %CP  /sec %CP  /sec %CP  /sec %CP
patty       604176M 1365k  99  733m  68  465m  37 3765k  86  1.2g  66 +++++ +++
Latency              6106us     334ms     219ms   60262us   77723us    1817us
Version  2.00       ------Sequential Create------ --------Random Create--------
patty               -Create-- --Read--- -Delete-- -Create-- --Read--- -Delete--
              files  /sec %CP  /sec %CP  /sec %CP  /sec %CP  /sec %CP  /sec %CP
                 16 +++++ +++ +++++ +++ +++++ +++ +++++ +++ +++++ +++ +++++ +++
Latency               186us     280us    2135us    3545us     765us    2350us
1.98,2.00,patty,1,1689666668,604176M,,8192,5,1365,99,750491,68,476046,37,3765,86,1309639,66,+++++,+++,16,,,,,+++++,+++,+++++,+++,+++++,+++,+++++,+++,+++++,+++,+++++,+++,6106us,334ms,219ms,60262us,77723us,1817us,186us,280us,2135us,3545us,765us,2350us
```

After close inspection, we can see that the raw sequential read and write of the disk are respectively 1.2GB/s and 733MB/s. Random read and write numbers are below 500ms per file, but cannot be reported more accurately by Bonnie++.