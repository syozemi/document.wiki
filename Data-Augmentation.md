**できました：**
https://gist.github.com/F-ridge/aca0b725860280cb235f05dcafb43060

**pictureフォルダをつくって、その中に細胞の種類ごとにフォルダを入れてつかう**

gray value variationはやってないです

論文では

* elastic deformation (key concept)
* shift
* rotation
* gray value variation

が扱われている。

    tf.random_crop
    tf.image.random_contrast
    tf.image.transpose_image
    tf.image.rot90
    tf.image.resize_images

~~あたりを使えばできるだろうか~~
→なんかうまくいかなかったのでOpencvでやった

~~http://qiita.com/Hironsan/items/e20d0c01c95cb2e08b94~~
~~http://qiita.com/Hironsan/items/d2a6364221c588867a60~~