Welcome to the csc139_project-1_sort_with_mult_threads wiki!


 /* * * * * * * * * * * * * * * * * * * * TEST RESULTS * * * * * * * * * * * * * * * * * * *
     1. Run InsertionSort using two threads with array sizes 10K, 100K and 300K.
                    1 thread [in ms]                                         2 threads [in ms]
     10 K           13|12|14|13|12|14                                        9|8|8|9|7|7
     100 K          1754|1600|1827|1824|1621                                 772|814|798|800|845
     300 K          11375|10962|11072|10822                                  5617|5621|5583|5944
     2. Run InsertionSort using four threads with an array size of 100K.
                     1 thread [in ms]                                         4 threads [in ms]
     100 K           981|907|1036|928|917                                     304|415|381|376383
     3. Run QuickSort using two threads with array sizes 1M, 10M and 100M.
                     1 thread [in ms]                                         2 threads [in ms]
     1M              133|263|128|133|208|130                                  73|215|81|61|73|90
     10M             1492|1494|1598|1701|1861                                 831|780|774|776|784
     100M            13606|13491|17184                                        8215|7352|8509
     4. Run QuickSort using four threads with an array size of 10M.
                     1 thread [in ms]                                         4 threads [in ms]
     10M             2003|2003|2143|1794|1511                                 634|623|629|626|673
     */
