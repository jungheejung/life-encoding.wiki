# 🌱 Purpose of this page: categorize cara's code into 4 categories
* hyperalignment
* annotation
* ridge regression
* variance partition

***

# 👩‍🚀 acronyms
* `aa`: between-subject anatomical alignment
* `ha`: between-subject hyperalignment
* `ws`: within-subject


***

# 👏  Identifying and Sorting code
### If you've walked through a code, please use the following keywords -- `hyperalign` `annotate` `ridge` `variance` --  in front of the code! 

### Deepanshi's To Do
* Dockerfile                       
* README.md                        
* `hyperalign` alignment_paired_t-test.py       
* alphas.py                        
* `hyperalign` ana.py                           
* `hyperalign` ana_correlation_analysis.py      
* `hyperalign` anatomical_isc.py                
* comp_top_ten_percent.py          
* compare_model_fits.py            
* correlation_analysis.py          
* cvu_rdm.pbs                      
* docker_r21d_dependencies.sh      
* `annotate` extract_features.py              
* extract_global_motion.py         
* extract_semantic_category_w2v.py 
* famfaceangles                    
* for_sam.py                       
* forward.pbs                      
* forward_map_corrs.py             
* get_alphas.py   
----------------     
### Heejung's To Do            
* `hyperalign` **get_min_max.py:** 
loads the anatomical-align/ hyper-align dataset and gets the min,max,5%,95% number. Q. what is this number? Hyperaligned beta coefficients?                   
* `hyperalign` **get_union_intersection.py**: grabs the union of ws and anatomical alignment, grabs the intersection of ws and anatomical alignment. Q. the intersection/union of "vertices", correct?        
* `hyperalign` **group_correlation_test.py**: t-test between 1) average fisher z of ws and ha vs 2) average fisherz of ws and aa       
* `hyperalign` **group_smoothness_test.py**: using AFNI/SUMA's SurfFWHM, calculates the smoothness in aa, ha, ws. This method is different from the group correlation test and thinking over it would be helpful.     
* `hyperalign` hyperalignment.py                
* `hyperalign` **hyperalignment_cvu.pbs**: wrapper script for submitting `all_ridge.py`        
* isc.pbs: wrapper script for isc.py
                          
* isc.py: 
> * input: 
> > sam_data_dir = '/idata/DBIC/snastase/life' <br>
> > data_dir = '/idata/DBIC/cara/life/ridge/models'<br>
> > mvpa_dir = '/idata/DBIC/cara/life/pymvpa/'<br>
> > hyperalignmed data: mvpa_dir, 'search_hyper_mappers_life_mask_nofsel_lh_leftout_{0}.hdf5'<br>
> * output: 
> > 1. mv.niml.write(os.path.join(data_dir, '{0}_isc_run{1}_vsmean.lh.niml.dset'.format(model, run)), lh) 
> > 2. isc per runs are stacked and saved as : /idata/DBIC/cara/life/ridge/models/isc mv.niml.write(os.path.join(data_dir, 'isc/{0}_isc_vsmean.lh.niml.dset'.format(model)), np.mean(lh_avg_stack, axis=0)[None,:])                        
* load_files.py                    
* make_predictions.py              
* narrative_actions.csv            
* narrative_model.py              
* narrative_nouns.csv              
* niml                             
* old_codes                        
* partition_variance.py            
* pca.py                           
* plot_point_spread.py             
* rdm_isc.py

***

### Xiaochun's To Do
* ridge_regression.py
* save_for_suma.py
* save_hyper_data.py
* save_masked_niml.py
* save_niml.py
* save_nuisance.py
* search_ISC.py
* search_RDMs.py
* semantic_categories
* slh.py
* slh_combined.lh.niml.dset
* slh_correlation_analysis.py
* slh_corrs.lh.niml.dset
* stats.py
* ts_corrs.py
* utils
* visual_model.py
* visuals.py
* `annotate` w2v.py