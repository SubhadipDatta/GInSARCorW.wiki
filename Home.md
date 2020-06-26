# GInSARCorW: GACOS InSAR Correction Workflow

### Import files location
> i1m<-system.file("td","20170317.ztd.rsc",package = "GInSARCorW") # GACOS phase delay image of time one (T1).\
> i2m<-system.file("td","20170410.ztd.rsc",package = "GInSARCorW") # GACOS phase delay image of time two (T2).\
> unw_pha<-raster(system.file("td","Unw_Phase_ifg_17Mar2017_10Apr2017_VV.img",package = "GInSARCorW")) # Unwrap phase image of sentinel-1(rectified).
### Import GACOS product
> GACOS_ZTD_T1<-GACOS.Import(i1m,F) # Import T1 phase delay.\
> GACOS_ZTD_T2<-GACOS.Import(i2m,F) # Import T2 phase delay.
![Phase delay of time one](img_src_for_wiki/t1.png)
![Phase delay of time two](img_src_for_wiki/t2.png)
### Import unwraped & coherence image.
> unw_pha<-raster(system.file("td","Unw_Phase_ifg_17Mar2017_10Apr2017_VV.img",package = "GInSARCorW"))\
> crs(unw_pha)<-CRS("+proj=longlat +datum=WGS84 +no_defs")\
> coh_band<-raster(system.file("td","coh_IW2_VV_17Mar2017_10Apr2017.img",package = "GInSARCorW"))\
> crs(coh_band)<-CRS("+proj=longlat +datum=WGS84 +no_defs")
### Calculate phase difference between two times.
> dztd<-d.ztd(GACOS_ZTD_T1,GACOS_ZTD_T2)
### Resampling Phase delay products to Unwrapped phase.
> re_dztd<-d.ztd.resample(unw_pha,dztd)
### Delay correction on unwrapped image.
> coh_band<-setMinMax(coh_band)\
> mcoh<-coh_band==maxValue(coh_band)\
> mcoh[mcoh==0]<-NA\
> mcoh<-rasterToPoints(mcoh,spatial = F)\
> unw_phase<-GACOS.PhCor(unw_pha,re_dztd,0.055463,inc_ang=90,ref_lat=mcoh[2],ref_lon=mcoh[1]) 
### convert Phase to displacement
> dispm<-Phase.to.disp(unw_phase,0.055463,unit="m",0)
### Mask out areas with low coherence
> cohm<-coh.mask(dispm,coh_band,threshold=0.4)