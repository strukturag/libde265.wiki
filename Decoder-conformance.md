decoding results for conformance bitstreams

correct decoding:
* AMP_[ABDEF]
* AMVP_[ABC]
* CAINIT_[ABCDEFGH]
* CIP_[ABC]
* DBLK_[ABCDEFG]
* DELTAQP_[ABC]
* DSLICE_[ABC]
* ENTP_C
* EXT_A
* HRD_A
* ipcm_[ABCDE]
* IPRED_[ABC]
* LS_[AB]
* LTRPSPS_A
* MAXBINS_[ABC]
* MERGE_[ABCDEFG]
* MVCLIP_A
* MVDL1ZERO_A
* MVEDGE_A
* NUT_A
* OPFLAG_A
* PICSIZE_[ABCD]
* PMERGE_[ABCDE]
* POC_A
* PPS_A
* PS_[AB]
* RAP_[AB]
* RPLM_[AB]
* RPS_[ABCDEF]
* RQT_[ABCDEFG]
* SAO_[ABCDEFG]
* SDH_A
* SLICES_A
* SLIST_[ABCD]
* SLPPLP_A
* STRUCT_[AB]
* TILES_[AB]
* TMVP_A_MS_[23]
* TSCL_[AB]
* TSKIP_A
* TUSIZE_A
* VPSID_A
* WP_[AB]
* WPP_[ABCDEF]

incorrect decoding:
* none, all streams decode correctly

unsupported:
* TSUNEQBD_A_MAIN10
* WP_MAIN10_B
* WPP_[ABCDEF]_MAIN10
