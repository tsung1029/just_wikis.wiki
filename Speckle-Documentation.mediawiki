This section configures zpulse laser pulse. One of these sections must exist for all the required zpulses . Note that contrary to what happens in the antenna sections it is not necessary to write a preceding section specifying the number of zpulses to use. The user simply needs to write a zpulse section for every zpulse required. This section accepts the following data: ('''note that the parameters specified are for the electric and magnetic field, not the intensity''') 

* '''type''', character(*), default = "box"
* '''iflaunch''', bool, default = .true.
* '''a0''', real, default = 1.0
* '''omega0''', real, default = 10.0
* '''phase''', real, default = 0.0
* '''chirp_order''', integer, default = 0
* '''chirp_coefs''', real(4), def ault = 0
* '''per_chirp_order''', integer, default = 0
* '''per_chirp_coefs''', integer, default = 0
* '''pol_type''', integer, default = 0
* '''pol''', real, default = 90.0
* '''propagation''', character(*), default = "forward"
* '''direction''', integer, default = 1
* '''lon_type''', character(*), default = "polynomial"
* '''lon_start''', float, default = 0.0
* '''lon_rise''', float, default = 3.1415
* '''lon_fall''', float, default = 3.1415
* '''lon_flat''', float, default = 0.0
* '''lon_duration''', float, default = 0.0
* '''lon_x0''', float, default = -huge(1.0)
* '''lon_range''', float, default = 0.0