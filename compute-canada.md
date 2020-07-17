This page is a logbook of my experiments with running jobs on Compute Canada, trying to find the best configuration for allocating resources.

### data-single-subject
#### experiment 1
~~~
#SBATCH --time=0-02:00        # time (DD-HH:MM)
#SBATCH --ntasks=20           # number of MPI processes
#SBATCH --mem-per-cpu=8192    # memory; default unit is megabytes

   Account      User        JobID               Start                 End  AllocCPUS    Elapsed                      AllocTRES    CPUTime     AveRSS     MaxRSS MaxRSSTask MaxRSSNode        NodeList ExitCode                State 
---------- --------- ------------ ------------------- ------------------- ---------- ---------- ------------------------------ ---------- ---------- ---------- ---------- ---------- --------------- -------- -------------------- 
def-jcohe+    jcohen 46115600     2020-07-14T11:39:54 2020-07-14T12:38:24         20   00:58:30 billing=40,cpu=20,mem=160G,no+   19:30:00                                                cdr[669,699]      0:0            COMPLETED 
def-jcohe+           46115600.ba+ 2020-07-14T11:39:54 2020-07-14T12:38:24         15   00:58:30         cpu=15,mem=120G,node=1   14:37:30  10773879K  10773879K          0     cdr669          cdr669      0:0            COMPLETED 
def-jcohe+           46115600.ex+ 2020-07-14T11:39:54 2020-07-14T12:38:24         20   00:58:30 billing=40,cpu=20,mem=160G,no+   19:30:00    247.50K       285K          1     cdr699    cdr[669,699]      0:0            COMPLETED 
~~~

#### experiment 2
~~~
#SBATCH --time=0-01:00        # time (DD-HH:MM)
#SBATCH --ntasks=20           # number of MPI processes
#SBATCH --mem-per-cpu=16384   # memory; default unit is megabytes

   Account      User        JobID               Start                 End  AllocCPUS    Elapsed                      AllocTRES    CPUTime     AveRSS     MaxRSS MaxRSSTask MaxRSSNode        NodeList ExitCode                State 
---------- --------- ------------ ------------------- ------------------- ---------- ---------- ------------------------------ ---------- ---------- ---------- ---------- ---------- --------------- -------- -------------------- 
def-jcohe+    jcohen 45670476     2020-07-08T18:18:12 2020-07-08T18:48:34         20   00:30:22 billing=80,cpu=20,mem=320G,no+   10:07:20                                                      cdr471      0:0            COMPLETED 
def-jcohe+           45670476.ba+ 2020-07-08T18:18:12 2020-07-08T18:48:34         20   00:30:22         cpu=20,mem=320G,node=1   10:07:20  11860564K  11860564K          0     cdr471          cdr471      0:0            COMPLETED 
def-jcohe+           45670476.ex+ 2020-07-08T18:18:12 2020-07-08T18:48:35         20   00:30:23 billing=80,cpu=20,mem=320G,no+   10:07:40        96K        96K          0     cdr471          cdr471      0:0            COMPLETED 
~~~

### data-multi-subject
#### multi-cedar-ntasks250-mempercpu16384
~~~
#SBATCH --time=0-05:00        # time (DD-HH:MM)
#SBATCH --ntasks=250          # number of MPI processes
#SBATCH --mem-per-cpu=16384   # memory; default unit is megabytes

   Account      User        JobID               Start                 End  AllocCPUS    Elapsed                      AllocTRES    CPUTime     AveRSS     MaxRSS MaxRSSTask MaxRSSNode        NodeList ExitCode                State 
---------- --------- ------------ ------------------- ------------------- ---------- ---------- ------------------------------ ---------- ---------- ---------- ---------- ---------- --------------- -------- -------------------- 
def-jcohe+    jcohen 46139273     2020-07-14T21:03:27 2020-07-15T01:04:16        250   04:00:49 billing=1000,cpu=250,mem=4000+ 41-19:24:10                                             cdr[1764-1765,+    0:125        OUT_OF_MEMORY 
def-jcohe+           46139273.ba+ 2020-07-14T21:03:27 2020-07-15T01:04:16          1   04:00:49           cpu=1,mem=16G,node=1   04:00:49  16578593K  16578593K          0    cdr1764         cdr1764    0:125        OUT_OF_MEMORY 
def-jcohe+           46139273.ex+ 2020-07-14T21:03:27 2020-07-15T01:04:19        250   04:00:52 billing=1000,cpu=250,mem=4000+ 41-19:36:40     416329       575K          2    cdr1767 cdr[1764-1765,+      0:0            COMPLETED 
~~~

#### multi-cedar-ntasks40-mempercpu16384
~~~
#SBATCH --time=0-09:00        # time (DD-HH:MM)
#SBATCH --ntasks=40           # number of MPI processes
#SBATCH --mem-per-cpu=16384   # memory; default unit is megabytes

   Account      User        JobID               Start                 End  AllocCPUS    Elapsed                      AllocTRES    CPUTime     AveRSS     MaxRSS MaxRSSTask MaxRSSNode        NodeList ExitCode                State 
---------- --------- ------------ ------------------- ------------------- ---------- ---------- ------------------------------ ---------- ---------- ---------- ---------- ---------- --------------- -------- -------------------- 
def-jcohe+    jcohen 46189141     2020-07-15T18:09:53 2020-07-15T20:46:44         40   02:36:51 billing=160,cpu=40,mem=640G,n+ 4-08:34:00                                             cdr[783,787,81+    0:125        OUT_OF_MEMORY 
def-jcohe+           46189141.ba+ 2020-07-15T18:09:53 2020-07-15T20:46:44          3   02:36:51           cpu=3,mem=48G,node=1   07:50:33  41430699K  41430699K          0     cdr783          cdr783    0:125        OUT_OF_MEMORY 
def-jcohe+           46189141.ex+ 2020-07-15T18:09:53 2020-07-15T20:47:03         40   02:37:10 billing=160,cpu=40,mem=640G,n+ 4-08:46:40     223641       502K          3     cdr813 cdr[783,787,81+      0:0            COMPLETED 

Log from one subject:
OS: linux (Linux-3.10.0-1062.12.1.el7.x86_64-x86_64-with-centos-7.7.1908-Core)
CPU cores: Available: 32, Used by SCT: 1
RAM: MemTotal:       528295492 kB
total        used        free      shared  buff/cache   available
Mem:         515913       80352      411533        2416       24027      430505
Swap:             0           0           0
~~~

#### multi-niagara-nodes4-cpus80
~~~
#SBATCH --time=0-09:00        # time (DD-HH:MM)
#SBATCH --nodes=4
#SBATCH --cpus-per-task=80   # number of OpenMP processes

       JobID      User         Account AllocNodes               Start                 End    Elapsed                      AllocTRES    CPUTime        NodeList ExitCode       State 
------------ --------- --------------- ---------- ------------------- ------------------- ---------- ------------------------------ ---------- --------------- -------- ----------- 
     3713484    jcohen      def-jcohen          4 2020-07-16T12:07:14 2020-07-16T15:12:10   03:04:56     billing=160,cpu=320,node=4 41-02:18:40 nia[0040,0060,+      0:0   COMPLETED 
3713484.bat+                def-jcohen          1 2020-07-16T12:07:14 2020-07-16T15:12:10   03:04:56            cpu=80,mem=0,node=1 10-06:34:40         nia0040      0:0   COMPLETED 
3713484.ext+                def-jcohen          4 2020-07-16T12:07:14 2020-07-16T15:12:10   03:04:56     billing=160,cpu=320,node=4 41-02:18:40 nia[0040,0060,+      0:0   COMPLETED 

Log from one subject:
OS: linux (Linux-3.10.0-957.27.2.el7.x86_64-x86_64-with-centos-7.6.1810-Core)
CPU cores: Available: 80, Used by SCT: 1
RAM: MemTotal:       197698400 kB
total        used        free      shared  buff/cache   available
Mem:         193064       37345      125875       29052       29844      125520
Swap:             0           0           0

Observed in a few subjects:
MemoryError: Unable to allocate 600. MiB for an array with shape (384, 640, 320) and data type float64
~~~