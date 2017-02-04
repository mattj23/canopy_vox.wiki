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

Using the included python config.py tool we can generate a configuration json file from an existing one in order to avoid filling out all of the `input_files` manually.  My `canopy_vox` git repository exists in `~/work/canopy_vox`.  I can generate an input file from the sample `parallel_config.json`.

First I'll copy the sample configuration file out of the directory and call it `template.json', for I will base all of my configurations on this file from here on out.

    $ cp canopy_vox/sample_data/parallel_config.json template.json

Next I'll edit `template.json` to include the parameters I want.  This is most easily done through `vim` or `nano`, or whatever command line text editor is available on your system.

    // This is a configuration file for the program, which negates the need for
    // any interactive interface or complex command line argument.  Simply
    // specify the configuration file as the first command line argument and
    // the program will do the rest.
    {
        "input_files": ["sample_data/AkinsStation1c.asc"],
        "thinning_distance": 0.013,
        "scratch_directory": "/home/mattj23/scratch/voxel_scratch",
        "binning_distance": 5,
        "voxel_distance": 0.1
    }

Distances in the file are in meters, so the `voxel_distance` above corresponds with a 10cm voxel size, and the `binning_distance`, which corresponds to the size of the cubic spatial partitioning, is 5m.  

The `thinning_distance` is the minimum distance that points are allowed to be away from each other when the  various scans are combined.  This should be set to about the smallest distance between points in a single scan.  In the sample configuration file this is 1.3mm.  

Pay no attention to the `input_files` field, this will be generated using the configuration tool.

To create the final configuration file, I use the `config.py` script in the `tools` directory.  This script takes a template configuration file and a directory full of `*.pts` files and prints a configuration for that input set to the screen.  When you've checked that the output makes sense you can direct it to a file.

    $ python3 canopy_vox/tools/config.py template.json ~/data/herty_points/

Produces the output: 

    {
        "thinning_distance": 0.013,
        "scratch_directory": "/home/mattj23/scratch/voxel_scratch",
        "input_files": [
            "/home/mattj23/data/herty_points/HertyStation4.pts",
            "/home/mattj23/data/herty_points/HertyStation3.pts",
            "/home/mattj23/data/herty_points/HertyStation2.pts",
            "/home/mattj23/data/herty_points/HertyStation5.pts",
            "/home/mattj23/data/herty_points/HertyStation1.pts",
            "/home/mattj23/data/herty_points/HertyStation8.pts",
            "/home/mattj23/data/herty_points/HertyStation9.pts",
            "/home/mattj23/data/herty_points/HertyStation7.pts"
        ],
        "binning_distance": 5,
        "voxel_distance": 0.1
    }

I am satisfied from this so I direct it to a file named `herty.json`.  (If you don't know, pressing the up arrow key at a terminal will cycle through commands from your history, saving you from retyping them.  Judicious use of tab completion and the history make using the shell considerably easier).

    $ python3 canopy_vox/tools/config.py template.json ~/data/herty_points/ > herty.json 


## Running the program

This will vary by system, so you will most likely need to be in contact with the system administrator to figure out how best to run an MPI job on your system. 

On the Georgia Southern cluster it's done through `srun` or `sbatch`.  The actual executable is `mpi_voxels` and the necessary command line argument is the configuration file. 

Here's how I would run it on `srun` on the GSU cluster:

    $ screen
    $ srun --mpi=pmi2 -n20 canopy_vox/bin/mpi_voxels herty.json

## Capturing output

When the MPI program is finished, it will leave a file named `combined_results.sparsevox` in the directory it was run from.  The scratch directory should be clean and the input files untouched.

It's best to rename and compress this file before transferring it back to your local machine using `scp`.

    $ mv combined_results.sparsevox herty.sparsevox
    $ gzip herty.sparsevox

