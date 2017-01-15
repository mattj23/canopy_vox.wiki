# Sample usage

This page demonstrates sample usage of the voxelization tool as of commit cb81b3, January 14, 2017, on the Georgia Southern Talon cluster.  Keep in mind the software is still under development, so the workflow is still rough around the edges.

## Transfer files

Using the transfer-talon.georgiasouthern.edu hostname, transfer the .pts files into a single directory.  In my case I'll put them on `~/data/herty_points/`

    scp -r herty_points/ mattj23@talon-transfer.georgiasouthern.edu:~/data
    HertyStation8.pts                        100%  286MB   1.6MB/s   03:01    
    HertyStation9.pts                        100%  272MB   1.6MB/s   02:54    
    HertyStation4.pts                        100%  237MB   1.4MB/s   02:45    
    HertyStation3.pts                        100%  301MB   1.3MB/s   03:49    
    HertyStation2.pts                        100%  242MB   1.4MB/s   02:48    
    HertyStation7.pts                        100%  309MB   1.4MB/s   03:39    
    HertyStation5.pts                        100%  305MB   1.5MB/s   03:25    
    HertyStation1.pts                        100%  288MB   1.5MB/s   03:13   

