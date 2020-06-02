🌱  Purpose of this page: categorize cara's code into 4 categories
* hyperalignment
* annotation
* ridge regression
* variance partition

acronyms
aa: between-subject anatomical alignment
ha: between-subject hyperalignment
ws: within-subject

👏  If you've walked through a code, please use the following keywords 
-- `hyperalign` `annotate` `ridge` `variance` --  in front of the code! 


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
* `hyperalign` **get_min_max.py:** loads the anatomical-align/ hyper-align dataset and gets the min,max,5%,95% number. Q. what is this number? Hyperaligned beta coefficients?                   
* `hyperalign` get_union_intersection.py: grabs the union of ws and anatomical alignment, grabs the intersection of ws and anatomical alignment. Q. the intersection/union of "vertices", correct?        
* `hyperalign` group_correlation_test.py: t-test between 1) average fisher z of ws and ha vs 2) average fisherz of ws and aa       
* group_smoothness_test.py         
* `hyperalign` hyperalignment.py                
* `hyperalign` hyperalignment_cvu.pbs           
* isc.pbs                          
* isc.py                           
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
--------------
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