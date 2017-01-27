Welcome to the RESERVOIRS wiki!

# Purpose
The RESERVOIRS module is an addition to the EMC3-EIRENE user defined post-processing routines. It is used to provide the total plasma source, and the total number of particles in the confined edge and SOL regions of a tokamak or stellerator plasma separately. 

The definition of "confined edge" or "SOL" is up to the user to define either through the connection length mode or the zone type mode:
## Connection Length
Using the Connection Length mode, the routine defines grid cells as being either confined or in the SOL based on their wall to wall connection length. For an axisymmetric tokamak plasma or typical stellerator plasma, altering this value should rapidly reach the point where increasing the connection length no longer changes the values of the source and total particles in each reservoir. For systems where RMPs are applied, changing the value of the connection length threshold will increase how much of the system is included in the SOL until the maximum connection length traced in the connection_length file is reached.
## Zone Type
Using the Zone Type mode will separate the SOL from the confined region based on the poloidal zone integer tags used in the grid generator.
# Necessary Supporting Codes and Files
* Compiled EMC3-EIRENE code
* A converged solution of interest
* A CONNECTION_LENGTH file for the EMC3 computational grid of the solution of interest. Instructions for obtaining this are also found below.
# Instructions
First you'll need to update your version of Emc3-Eirene and recompile. 
1. Add the RESERVOIRS.f90 file to /emc3/USER/
2. Add the following lines of code to post_user.f:
   
>     case(3142)
>         call RESERVOIRS (I2, I3)

3. Add a reference to RESERVOIRS.f90 and RESERVOIRS.o in the emc3 make file in /emc3/COMP/ . Don't forget that you'll need 4. to add a reference to part_bal.o in "# additional elements" in "MD3 = " too.
5. Recompile emc3.
6. Celebrate.

Next, you'll need to verify that you have a CONNECTION_LENGTH file in your run folder. If not, you can generate one by using the following code as your input_post.ctr:
  
>       * Program control                                              
>       1    63410               ! Global iteration, RANSET
>       * here begin *
>       * SUB. ITER  TRANSPORT 
>       1     1                 ! interations, calculations included
>       POST_PROCESSING
>       20  25 0 0 !I1=20 calls connection length, I2=25 means 25 B lines per cell
>       1.e5 0 0 0    ! CTRP_R(1)=1.e5 means the maximum trace length will be 1.e5 cm
>       END
>       FIN

You should then see files appear in your run folder called "CONNECTION_LENGTH", "CONNECTION_LENGTH_BW", "CONNECTION_LENGTH_FW", "CONNECTION_LENGTH_SHORTEST". This calculation will take some time (but luckily you only need to do it once) so go grab a coffee.

Back? Calculation done? Good.

Next you'll need to run another post processing routine by editing your input file to:

> > >      * Program control                                              
> > >      1    63410               ! Global iteration, RANSET
> > >      * here begin *
> > >      * SUB. ITER  TRANSPORT 
> > >      1     1                 ! interations, calculations included
> > >      POST_PROCESSING
> > >      -3142  2 0 0 !I1=-3142 calls RESERVOIRS, I2=2 indicates using the Lc definition of reservoirs
> > >      1.e5 0 0 0    ! CTRP_R(1)=1.e5 is the connection length to be used in cm
> > >      END
> > >      FIN

This routine will use the connection length of a computational box to sort which boxes are confined and which are in the SOL. For instance, for the input shown above, the code will take the region defined by connection lengths that are less than 1000 meters, and the source and particles in these regions will be sorted into one bin. Any cells that have a connection length longer than 1000 meters will be considered part of the confined edge. The code will then output:

>     POST_PROCESSING     
>      reservoir      source strength [A]    # particles
>                0   33.816000000000003     
>                1   240.05490593527324        2.5300176172566147E+019
>                2   2726.1284790437207        6.6628755738151916E+018

Reservoir 0 will be the source strength across the inner modeling surface.
Reservoir 1 will be the confined region.
Reservoir 2 will be the SOL region.

# Remaining Work to be Done
The Zone Type mode is currently non-functional.
