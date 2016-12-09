### So long story short this is going to be the page where we keep our information regarding developing the benchmarks and stuff, in addition to including various commands for actually running the program    
  
This page of the wiki so far will be very rough until we hash out what exactly we're going to be doing.

> The following command is what John Stratton had sent us in an email on October 27th, 2016.  
> However, please note that with the current version of the program we have, this line will not run  
>    
> `./simulation -x 50 -w 10 -y 4 -i set151113.params -s 1000 -M 6 -V 600 -Y 600 -Z 600 -Q 600 -r gradient1.txt -u perturb.txt -t -D output -L 1 ` 
>   
> The reason for this is the fact that in this current version of code that we have, the parameter ` -Q ` currently does not have any role or function, so attempting to run this will result in an error.  
>    
> I have successfully run this code, without any benchmarking as follows:  
> `./simulation -x 50 -w 10 -y 4 -i set151113.params -s 1000 -M 6 -V 600 -Y 600 -Z 600 -r gradient1.txt -u perturb.txt -t -D output -L 1 `  
> However, when I did look at the results, I was not really sure what I was looking at, nor did it seem to pass any tests. It also did take a fair while to actually compile, but I did not run a timer or whatnot, so I'm unsure exactly how long it'll take, and whether or not it's "unreasonably long" in what John's checkpoint 1's standards are. - Eric 
  
### Update: like, 15 minutes later  
> So, after chatting briefly with some of the other group, it turns out scons is our savior.
> In order to compile using scons, you just need to navigate to the simulation directory and type in the following:  
> `scons`  
> However, this will compile without profiling enabled, BUT we can enable profiling(?) easily  
> `scons profiling=1`  
> We will need to continue working on this after class today    
  
### Benchmarking Methods:  

Here is where we should compile various potential benchmarking methods that we may use to actually measure the performance of this program.

Apparently we can use gprof, and this is covered in section 6.1 of the readme  
---
> 6.1: Profiling
>  
> Simulations take time and identifying performance bottlenecks can save you days of simulation time. We have spent a good amount of time optimizing the program but it can always be faster and any modifications may introduce their own overhead or decrease the performance of existing features. Therefore, compiling a program on Linux with profiling mode on (see Section 1) causes an execution of the program to produce a "gmon.out" file. This file, when analyzed with gprof, reveals how long the program spends in each function, among other things. This is a useful method for identifying performance bottlenecks that can then be optimized. To analyze the file with gprof, call ` gprof simulation gmon.out X ` , where simulation is the simulation executable and X is the file to write the profile information to.  
---
>  (note, that the command we're using is ` gprof simulation gmon.out > profile.txt `  
  

♪~ ᕕ(ᐛ)ᕗ (I have no clue what's going on)  
  
update december 9th 2016 ♪~ ᕕ(ᐛ)ᕗ i have more of an idea that's going on