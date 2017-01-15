# Sample usage

This page demonstrates sample usage of the voxelization tool as of commit cb81b3, January 14, 2017, on the Georgia Southern Talon cluster.  Keep in mind the software is still under development, so the workflow is still rough around the edges.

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

## Create directories

Currently we also need a scratch directory and an output directory.

    $ mkdir ~/scratch/herty_scratch
    $ mkdir ~/data/herty_output

## Create the config file

Using the included python config.py tool we can generate a configuration json file from an existing one in order to avoid filling out all of the `input_files` manually.  My `canopy_vox` git repository exists in `~/work/canopy_vox`.  I can generate an input file from the sample `parallel_config.json`.

    $ cd ~/work
    $ python3 canopy_vox/tools/config.py canopy_vox/sample_data/parallel_config.json ~/data/herty_points/

That prints this output to the screen, which I can check visually:

    {
        "output_directory": "/home/matt/voxel/output/",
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
        "scratch_directory": "/home/matt/voxel/scratch/",
        "thinning_distance": 0.01,
        "voxel_distance": 0.1
    }
     
Satisfied that the `input_files` are correct, I then save this output to a file.

    $ python3 canopy_vox/tools/config.py canopy_vox/sample_data/parallel_config.json ~/data/herty_points/ > herty.json


Then using `nano` or `vim` I edit the scratch directory and output directory to point to the folders made in the second step.

## Running the voxelization

This will vary by setup.  You should have built the binaries using `make`.

The executable for the parallel voxelization algorithm is `mpi_voxels`.  This can be invoked via srun or sbatch, and it needs the configuration file you created as a command line argument.

## Combining the results

Once finished, the results will be a series of `.sparsevox` files in the output directory.  You will probably want to combine these into a single file, which can be done through the use of the `combine_output.py` script.  This will create a single `combined.sparsevox` file in the output directory.

    $ python3 canopy_vox/tools/combine_output.py configs/herty.json 
    processing /home/mattj23/data/herty_output/worker3.sparsevox
    processing /home/mattj23/data/herty_output/worker2.sparsevox
    processing /home/mattj23/data/herty_output/worker1.sparsevox
    processing /home/mattj23/data/herty_output/worker0.sparsevox
    processing /home/mattj23/data/herty_output/worker7.sparsevox
    processing /home/mattj23/data/herty_output/worker11.sparsevox
    processing /home/mattj23/data/herty_output/worker6.sparsevox
    processing /home/mattj23/data/herty_output/worker10.sparsevox
    processing /home/mattj23/data/herty_output/worker13.sparsevox
    processing /home/mattj23/data/herty_output/worker5.sparsevox
    processing /home/mattj23/data/herty_output/worker12.sparsevox
    processing /home/mattj23/data/herty_output/worker4.sparsevox
    processing /home/mattj23/data/herty_output/worker8.sparsevox
    processing /home/mattj23/data/herty_output/worker9.sparsevox
    done processing, all data written to combined.sparsevox
