[:arrow_forward:](../wiki/Installation)

# **Demo System**

`DemoSystem` is designed to show how to use Enterprise Components. `DemoSystem` for Linux can be downloaded from [here](http://www.devnet.de/fileadmin/downloads/ec_v3.0.0_DemoSystem_Linux32bit_Lessons_1-3.tgz).

## Package content

`DemoSystem` is distributed as ready to install and use bundle with the following folder structure:

```bash
    DemoSystem
    |-- bin
    |   |-- ec                                  
    |   |   |-- components                      
    |   |   |   |-- accessPoint
    |   |   |   |-- dist
    |   |   |   |-- eodMng
    |   |   |   |-- .....
    |   |   |-- libraries
    |   |   |   |-- cfgRdr
    |   |   |   `-- qsl
    |   |   `-- tutorial
    |   |       |-- Lesson01
    |   |       |   |-- readme_Lesson01.txt
    |   |       |   `-- etc
    |   |       |       |-- access.cfg
    |   |       |       |-- dataflow.cfg
    |   |       |       |-- env.sh
    |   |       |       `-- system.cfg
    |   |       |-- Lesson02
    |   |       |   |-- readme_Lesson02.txt
    |   |       |   `-- etc
    |   |       |       |-- access.cfg
    |   |       |       |-- dataflow.cfg
    |   |       |       |-- env.sh
    |   |       |       `-- system.cfg
    |   |       |-- LessonXX
    |   |       |-- readme.txt
    |   |       `-- troubleshooting.txt 
    |   |-- q
    |   `-- yak
    |-- readme.txt
    `-- troubleshooting.txt
```
  
The main parts contain:
- Enterprise Components package (including `DemoSystem` configuration)
- `yak` process manager 32bit linux binary
- q 32bit linux binary
 
## Tutorial

To better understand how Enterprise Components work, we've prepared number of Lessons of increasing complexity which will guide you through the ins and outs of our components.

Each Lesson is:
- demonstrating one aspect of system design,
- incremental, containing all features and comments from the previous Lesson,
- described in a dedicated readme file (`readme_LessonXX.txt`)
- defined via its own configuration directory in the package `bin/ec/tutorial/LessonXX/etc/`
 
### Currently available Lessons

1. [Lesson01](../wiki/Lesson-1) - introduces initial `DemoSystem` with one table (`trade`) and three components (data generator (`gen`), data distributor (`tickHF`) and realtime database (`rdb`)
1. [Lesson02](../wiki/Lesson-2) - adds new table using template
1. [Lesson03](../wiki/Lesson-3) - adds historical database component (`hdb`)
1. Lesson04 - coming soon
  
## Notes on readme files

1. During package preparation `readme.txt` (along with `troubleshooting.txt`) is copied from `DemoSystem/bin/ec/tutorial/` to `DemoSystem/` so that files are visible to users from the main directory (`DemoSystem`).
    
1. Numbering used in all readme files denotes file in which it has been used:
    -  `0.X.X` - `readme.txt` file
    -  `1.X.X` - `readme_Lesson01.txt`
    -  `2.X.X` - `readme_Lesson02.txt`
    - `NN.X.X` - `readme_LessonNN.txt`

    For example:
    - point `0.5`   (`DemoSystem` system startup) is located in `readme.txt` file
    - point `1.3.9` (Check content of trade table) is located in `readme_Lesson01.txt`
    - point `3.3.2` (Manually trigger artificial eod) is located in `readme_Lesson03.txt`
  
1. Conventions used in readme files
    - execute `pwd` system command from DemoSystem directory:

        ```bash
        DemoSystem> pwd
        ```
    - execute q command `-100#trade` against `core.rdb` process on designated port number (for example using kdb+ studio):

        ```j
        q)/ execute on process core.hdb, port 17012
        q)-100#trade
        ```
        > Hint:
    
        > To determine port number for a process, see system.cfg for each Lesson (tutorial/LessonXX/etc/system.cfg) or when system is running, execute following yak command:
  
        ```bash
        DemoSystem> yak info \*
        ```
    
    - any output resulting from running a command is indented, for example:

        ```bash
        DemoSystem> ls -l
          bin
          etc -> bin/ec/tutorial/Lesson01/etc
          readme.txt
          troubleshooting.txt
        ```

[:arrow_forward:](../wiki/Installation)