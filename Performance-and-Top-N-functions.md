**Outdated**

Test platforms:
* OS: Ubuntu 12.10
* CPU: Intel Core I7 2630QM
* Memory: 6G

ducks_take_off-1280x720-intra.bin :  7.364508 fps

**Top N functions with perf:**

    51.52%  lt-dec265  libde265.so.0.0.0                  [.] transform_dct                           
    11.95%  lt-dec265  libde265.so.0.0.0                  [.] residual_coding                         
     6.34%  lt-dec265  libde265.so.0.0.0                  [.] scale_coefficients                      
     5.04%  lt-dec265  libde265.so.0.0.0                  [.] decode_CABAC_bit                        
     4.25%  lt-dec265  libde265.so.0.0.0                  [.] available_zscan                         
     3.14%  lt-dec265  libde265.so.0.0.0                  [.] transform_coefficients                  
     2.80%  lt-dec265  libde265.so.0.0.0                  [.] fill_border_samples                     
     1.96%  lt-dec265  libde265.so.0.0.0                  [.] intra_prediction_angular                
     1.90%  lt-dec265  libde265.so.0.0.0                  [.] decode_significant_coeff_flag           
     1.45%  lt-dec265  libde265.so.0.0.0                  [.] decode_CABAC_bypass                     
     0.90%  lt-dec265  libde265.so.0.0.0                  [.] get_SliceAddrRS                         
     0.89%  lt-dec265  libde265.so.0.0.0                  [.] transform_dst                           
     0.69%  lt-dec265  libde265.so.0.0.0                  [.] decode_coeff_abs_level_greater1         
     0.65%  lt-dec265  libde265.so.0.0.0                  [.] intra_prediction_planar                 
     0.47%  lt-dec265  libde265.so.0.0.0                  [.] set_QPY                                 
     0.42%  lt-dec265  libde265.so.0.0.0                  [.] intra_prediction_DC                     
