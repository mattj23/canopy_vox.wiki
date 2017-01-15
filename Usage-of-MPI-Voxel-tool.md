Usage of the parallel voxelization tool requires an MPI environment.  **Note that the algorithm absolutely cannot run with less than three processes,** but between ten and thirty are recommended in the project's current state.

Here I will demonstrate usage of the `mpi_voxels` program with a sample data set on the Georgia Southern University Talon cluster.

## Transfer files

Using the transfer-talon.georgiasouthern.edu hostname, transfer the .pts files into a single directory.  In my case I'll put them on `~/data/herty_points/`

    $ scp -r herty_points/ mattj23@talon-transfer.georgiasouthern.edu:~/data
    HertyStation8.pts                        100%  286MB   1.6MB/s   03:01    
    HertyStation9.pts                        100%  272MB   1.6MB/s   02:54    
    HertyStation4.pts                        100%  237MB   1.4MB/s   02:45    
    HertyStation3.pts                        100%  301MB   1.3MB/s   03:49    
    HertyStation2.pts                        100%  242MB   1.4MB/s   02:48    
    HertyStation7.pts                        100%  309MB   1.4MB/s   03:39    
    HertyStation5.pts                        100%  305MB   1.5MB/s   03:25    
    HertyStation1.pts                        100%  288MB   1.5MB/s   03:13 

## Scratch directory 

There needs to be a scratch directory for `mpi_voxels` to write temporary files to during the process.  These files will be cleaned up automatically by the program, but only one instance of `mpi_voxels` should be using a single scratch directory at a time for now.

I'll create one in `~/scratch`, and I will use it for all of my runs from here on out.

    $ mkdir ~/scratch/voxel_scratch 

## Create configuration file

We need a scra
