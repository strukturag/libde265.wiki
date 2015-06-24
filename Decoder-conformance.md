decoding results for conformance bitstreams

correct decoding (Main):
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
* PS_A  (PS_A appears to have an invalid PPS-RExt header)
* PS_B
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

correct decoding (Main 10):
* TSUNEQBD_A_MAIN10
* WP_MAIN10_B
* WPP_[ABCDEF]_MAIN10

correct decoding (RExt):
* GENERAL_8b_400_RExt_Sony_1
* GENERAL_8b_420_RExt_Sony_1
* GENERAL_8b_444_RExt_Sony_1
* GENERAL_10b_420_RExt_Sony_1
* GENERAL_10b_422_RExt_Sony_1
* GENERAL_10b_444_RExt_Sony_1
* GENERAL_12b_420_RExt_Sony_1
* GENERAL_12b_422_RExt_Sony_1
* GENERAL_12b_444_RExt_Sony_1
* CCP_8bit_RExt_QCOM
* CCP_10bit_RExt_QCOM
* CCP_12bit_RExt_QCOM
* TSCTX_8bit_RExt_SHARP_1
* TSCTX_8bit_I_RExt_SHARP_1
* TSCTX_10bit_I_RExt_SHARP_1
* TSCTX_10bit_RExt_SHARP_1
* TSCTX_12bit_I_RExt_SHARP_1
* TSCTX_12bit_RExt_SHARP_1
* ExplicitRdpcm_A_BBC_1
* ExplicitRdpcm_B_BBC_2
* Main_422_10_A_RExt_Sony_2
* Main_422_10_B_RExt_Sony_2
* PERSIST_RPARAM_A_RExt_Sony_2 (stream has an invalid Transform-Skip size, but still decodes without error)
* ADJUST_IPRED_ANGLE_A_RExt_Mitsubishi_1

incorrect decoding:
* none, all streams that are expected to decode, work correctly
