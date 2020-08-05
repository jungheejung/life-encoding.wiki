## opening niml dset
A = mv.niml.read($FILE)
A.samples[0] # actual values


## identify un-run participants
https://stackoverflow.com/questions/9157138/recursively-counting-files-in-a-linux-directory
```
for i in */ .*/ ; do 
    echo -n $i": " ; 
    (find "$i" -type f | wc -l) ; 
done
```

## submitting multiple variables for parallelization
https://stackoverflow.com/questions/18925068/how-to-pass-parameters-from-qsub-to-bash-script
```
for SUB in ${subjects[*]}; do
for RUN in {0..3}; do
mksub -F "${SUB} ${RUN}" /PATH/TO/YOURCODE
echo "Running ${SUB} ${RUN}"
done
done
```
## ipython testing
~/.conda/envs/haxby_mvpc/bin/ipython -> try running code
from tikreg import models
from tikreg import utils as tikutils

## setting python environment 

```
source /optnfs/common/miniconda3/etc/profile.d/conda.sh
cd
mkdir -p .conda/pkgs/cache .conda/envs
 
conda create --name NAME_OF_YOUR_ENV python=2.7 anaconda   
conda activate NAME_OF_YOUR_ENV
conda install -c conda-forge pymvpa2 nilearn scikit-learn pip
pip install git+https://github.com/gallantlab/tikreg.git
```
## troubleshooting installing tikreg
* error: option --single-version-externally-managed not recognized
* pip install wheel --upgrade
* pip install git+https://github.com/gallantlab/tikreg.git

## loading python environment
```
# check python env list
conda activate NAME_OF_YOUR_ENV # heejung's env is "haxby_mvpc"
```

## interactive nodes
```
mksub -I -X -l nodes=2:ppn=8 -l walltime=3:00:00
```

## Notes on ridge regression code
Cara's ridge regression calls for codes in 'utils'
must have that in any folder that you're running

There are wrapper scripts outside of cara's "life code"
`/ihome/cara/frontiers_18w`

## git annex & datalad
https://git-annex.branchable.com/walkthrough/
https://docs.gitlab.com/ee/administration/git_annex.html
https://git-annex.branchable.com/tips/Repositories_with_large_number_of_files/
```
git annex init
git annex add .
git commit -a -m added
```

## local mount
```
sshfs -p 22 f0042x1@discovery7:/dartfs/rc/lab/D/DBIC/DBIC/f0042x1/life-encoding/ ~/Documents/projects_local/cluster_projects -oauto_cache,defer_permissions,negative_vncache,allow_other,volname=cluster_projects
```

## questions
not the same dimension, 
the x train/test and y train/test
cara's code: train is 3 list bumpy array (e.g. one list: (366, 1200))