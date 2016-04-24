Done list:
- get initial version uploaded to GitHub
- (4/26/2016) Benchmark tiny-cnn. μCNN was about 10x faster on CIFAR with smart training in my unofficial test.  For MNIST tiny-cnn claims 98.8% accuracy 13 minutes. μCNN gives similar accuracy in about a minute, but the model configuration is not the same. Nevertheless, about 10x difference.  
- (4/26/2016) Cygwin compile working & makefile
- (4/24/2016) cross entropy
- (4/24/2016) finish version 1 of smart auto training

To do list:
- revisit adding ArrayFire to perform unwrap and dot.. was too slow the way I was doing it before
- add image deformation code back in
- add opencv utilities back with example include network visualization
- get softmax workin
- stochastic max pooling
- finish fractional max pool (the correct way)
- finish support for non-square elements
- conv stride > 1
- sliding window code with full image network processing
- lecun-like multi-dimensional embedding
- pairs training
- triplet training
- C wrapper
- python wrapper

