module star_studio.py contains: 

--------
 ### StarStudio:
  FIREstudio class for making mock hubble images with 
        attenuation along the line of sight. 

        Methods:
    
--------
 ### StarStudio.set_ImageParams:
  
            Input: 
                maxden=.01 -  controls the saturation of the image in a non-obvious way
                dynrange=100  -  controls the saturation of the image in a non-obvious way
                color_schem_nasa=True - 
--------
 ### Studio.set_ImageParams:
  
            Input:
                this_setup_id=None - string that identies this image setup in the cache,
                    use this to differentiate between things that might otherwise
                    be overwritten.
                use_defaults=False - flag to overwrite any kwargs that *aren't* passed in
                    this call to their default value. 

                frame_half_width=15 -  half-width of image in x direction
                frame_depth=15 - z-depth of image (thickness is 2*frame_depth)
                frame_center=None - center of frame in data space

                theta=0,phi=0,psi=0 - euler rotation angles

                aspect_ratio'=1 - shape of image, y/x TODO figure out if this is necessary to pass?
                pixels=1200, - pixels in x direction, resolution of image
                figure_label='' - string to be put in upper right corner
                scale_bar=True - flag to plot length scale bar in lower left corner
                noaxis=True - turns off axis ticks
                savefig=None - save the image as a png if passed a string
                fontsize=12 
                
                snapdir - path to simulation output
                snapnum -  which snapshot to open
                sim_name - name of simulation (i.e. m12i_res7100)
                
--------
 ### StarStudio.get_mockHubbleImage:
  
            Input:
                None

            Output:
                gas_out
                out_u
                out_g
                out_r
--------
 ### Studio:
  
    Input:
        snapdir - location that the snapshots live in
        snapnum - snapshot number
        cache_file_name - name of hdf5 cache file
    
    Methods:
--------
 ### Studio.load_SnapshotData:
  Binds simulation output to self.gas_snapdict and self.star_snapdict.

            Input:
                None
            Output:
                None
--------
 ### Studio.print_ImageParams:
  Prints current image setup to console.

            Input:
                None

            Output:
                None 