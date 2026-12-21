cASTD – TASTD brief documentation

cASTD is the compiler for ASTD specifications.  It is written in Java and it generates C++ programs. It takes as input an ASTD specification file “*<spec-name>*.json” produced by eASTD when an eASTD specification is saved.

Dependencies

- [Java](https://www.java.com/) : at least JDK 1.8 (i.e., Jave SE 8 or later)

- C++ compiler v11 or later, than can be run as command “g++”

  - MAC OS : use clang from Xcode or Brew

  - Windows : use [https://www.mingw-w64.org/](https://www.mingw-w64.org/)

- Make utility

Installation

- Download [castd.jar](https://usherbrooke-my.sharepoint.com/:f:/g/personal/fram1801_usherbrooke_ca/EhFCgrM8H5VNlXsyXujgXnMBPXUpkPHQrrrIv4XKl8VBWg?e=FakTLF) in some directory *<dir>*

Run cASTD

- Run command “java -jar *<dir>*/castd.jar -s *<spec-name>*.json  -o *<output-dir>*”

  1. It will produce in *<output-dir>*

     1. *<A>*.cpp : the C++ source code implementing the first top level ASTD found in the ASTD specification, denoted here by *<A>*.

        1. Use option -m to choose another top-level ASTD

     2. *<A>* : the compiled and linked version of *<A>*.cpp

  2. You can run the generated program by executing “*<A>*” in a terminal.

- Run command “java -jar *<dir>*/castd.jar -h” to get a full list of cASTD options.

cASTD options

- -c

  - Condition optmization. Tries to optimize the if conditions to only check them one time per event. **Not ready, the current optimization does not** **do** **what it** **is supposed to**.

- -d

  - Debug. cASTD prints messages when completing necessary steps. For example. it prints “parser complete” when the parser is successfully complete.

- -e

  - Show the execution state. **I suppose it was used it** **iASTD**.

- -f

  - Use shorthand event format or json event format or both in the compiled program. **I don’t know what that is used for.**

- -h

  - Show the helper.

- -I

  - Include custom headers.

- -it

  - Changes the initial time (in seconds) of a **simulation**.

- -k

  - Kappa optimization. Some kappa optimization is done automatically.

- -L

  - Include external libraries.

- -m

  - Choose the main ASTD.

- -o

  - Choose the output source.

- -s

  - Choose the ASTD specification json file.

- -sf

  - Step acts as a flow. It is used to change the behavior of a Step. **After discussion with** **Amel, Marc decided that it was not so useful. A user can achieve** **Step as flow** **with the use of a Flow operator.**

- -step

  - Define the value of a step (in seconds).

- -ts

  - The produced code will be a time simulation.

- -v

  - Shows the cASTD version.

*Special* names

- Step: step routine event, mark the passage of time.

- cst: current system time. System clock. 

- last_event_time: time of the last event.

- last_event_step: time of the last step.

**Warning:** **These special names are not meant to be used as** **variable names** **or** **ASTDs** **names. Using** **cst** **inside a guard or an action is also highly not recommended** **since it points to the system clock. The system clock does not start at 0, using it to define guards or actions may lead to undesirable behavior.** **It is recommended to define a variable of type** **Timer,** **which** **has functions to** **help comparing times.**

**Warning** **2:** **cst** **is defined in nanoseconds, any time definition will also be in nanoseconds. Defining the value of a delay 1 second is further converted in 1000000000 nanoseconds. Using time in a guard must be in nanoseconds.**

Type Timer

Type Timer is automatically defined when using a TASTD. However, it is not automatically defined inside eASTD, if a user wants to use Timer and its functions, it is necessary to create a type Timer inside eASTD.

Timer has four functions that allow comparison with cst and get the current value of a timer.

- bool expired(**double** duration)

  - This function verifies if the timer has reached a value greater than the duration. It compares cst – timer > duration and return the boolean answer.

- std::time_t getPassedTime()

  - This function returns cst – timer. In other words, it returns the value of the timer.

- std::time_t getTimeStamp()

  - This function returns the stored time stamp of the timer.

- void reset_clock()

  - This function assigns cst to the timer, what results in a reset of the timer.

When using Timer as a variable type, define initial value to 0, then it will start with cst value.

Simulation in TASTD

Simulating time instead of waiting for the system clock time to pass is useful to observe future events. With the option –ts it is possible to simulate an environment where time is controllable.

In this environment time passes only when a Step arrives, similarly to Stateflow. Simulation has two functions to control the time flow.

- AdvanceOf(time_unit, value)

  - Advances time of <value> <time_unit>.

    - value accepts *double*.

    - time_unit accepts *hour, min, sec,* *millisec, microsec,* *nanosec*.

- AdvanceOf(*hour*:*min*:*sec*:*millisec*:*microsec*:*nanosec*)

    - Advances time of the provided value.

- AdvanceTo(time_unit, value)

  - Advances time to <value> <time_unit>.

    - value accepts *double*.

    - time_unit accepts *hour, min, sec,* *millisec, microsec,* *nanosec*.

- AdvanceTo(*hour*:*min*:*sec*:*millisec*:*microsec*:*nanosec*)

  - Advances time to the provided value.

**Warning: In simulation an infinite number of events may occur in a finite time** **(if a step never** **occurs, time does not pass), what is impossible in practice.**

**Warning 2: Time does not go down.**
