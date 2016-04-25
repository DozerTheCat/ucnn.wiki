Done list:
- (4/26/2016) Benchmarked tiny-cnn. μCNN was about 10x faster on CIFAR with smart training in my unofficial test.  For MNIST tiny-cnn claims 98.8% accuracy 13 minutes. μCNN gives 90% accuracy in 30 seconds, but the model configuration is not the same. Nevertheless, it supports >10x difference. Why aren't others doing smart training? It's only a matter of time...   
- (4/26/2016) Cygwin compile working & makefile. 
- (4/24/2016) Cross entropy loss added. Can specify loss function (cost) at start of epoch. 
- (4/24/2016) Finish version 1 of smart auto training. 
- (4/19/2016) Initial version uploaded to GitHub.

To do list:
- revisit adding ArrayFire to perform unwrap and dot.. was too slow the way I was doing it before
- add image deformation code back in
- dropout
- batch normalization
- unwrap trick to speed convolutions
- add opencv utilities back with example include network visualization
- get softmax working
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

