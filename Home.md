### [UIImage imageWithContentsOfFile:] 使用中的一个坑

在开发中用 UICollectionView 生成一个列表, 其它一个图片是本地处理过的图片 用的 [UIImage imageWithContentsOfFile:] 方式加载图片

在reloadData 后所有的 Cell 内图片都变成了最后一个图片

发现所有的 Model 和图片地址都没有改变   图片内容变了. 

就是 [UIImage imageWithContentsOfFile:] 的问题  

问题原因: 
第一次处理的时候  用的是一个本地地址 加载出了实际的图片内容
后续加载的时候  本地地址用的是相同的地址会把前一个覆盖掉

[UIImage imageWithContentsOfFile:] 的机制是内存警告或者不用的时候 会释放,  再用的时候去本地读取图片  这个时候再去读取的是最后一次处理成功的图片
就造成了现在的都是最后一个图片的问题

解决办法:  用 NSData 做一层隔离
NSData *imgData = [NSData dataWithContentsOfFile:path];
UIImage *img = [UIImage imageWithData:imgData];

