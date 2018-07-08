In this wiki, we will discuss various methods that can be used to make machine learning algorithms more efficient in terms of space, time, and energy consumption. The main focus of these efficient algorithms is for inference time rather than training the models themselves.

## Knowledge Distillation

## Deep Compression: Pruning
![Pruning](https://aitrends.com/wp-content/uploads/2017/12/12-22Pruning-2.jpg)

## Deep Compression: Weight Sharing

## Deep Compression: Quantization and Huffman Encoding

## SquezeNet

### Key Strategies
1. Replace 3x3 filters with 1x1 filters
2. Decrease the number of input channels to 3x3 filters
3. Downsample late in the network so that convolution layers have large activation maps

### Fire Module
![Fire Module Image](https://cdn-images-1.medium.com/max/1000/1*C4Y78hoaN0hPxyWJnkG5vQ.png)

A Fire module is comprised of: a squeeze convolution layer (which has only 1x1 filters), feeding into an expand layer that has a mix of 1x1 and 3x3 convolution filters. We expose three tunable dimensions (hyper-parameters) in a Fire module: s1x1, e1x1, and e3x3. In a Fire module, s1x1 is the number of filters in the squeeze layer
(all 1x1), e1x1 is the number of 1x1 filters in the expand layer, and e3x3 is the number of 3x3 filters in the expand layer. When we use Fire modules we set s1x1 to be less than (e1x1 + e3x3), so the squeeze layer helps to limit the number of input channels to the 3x3 filters

## LCNN

## XNOR-Net