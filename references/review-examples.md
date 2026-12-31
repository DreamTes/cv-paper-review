# 英文短评示例

以下均为虚构情境。根据稿件取舍，不套用条数或句式。

## 同一项实验，结论不同

新系统同时换了检测头和骨干。若作者把增益归给检测头，可以写下面这条意见。

> Table 3 changes both the backbone and the detection head. What ties the gain specifically to the head?

若论文只报告两套完整系统在同一测试集上的表现，并已说明结构差异，就删去这条归因质疑。

## 同一数学性质，何时值得写

作者把召回提升归因于评分平方后有更多小目标进入前五名。若对同一组正分数只做平方，这个解释就有疑问。

> Squaring positive scores preserves their order. How could this step alone bring more small objects into the top five?

若作者只说平方后通过固定阈值的候选框变了，排序不变与这个解释相容，省略这条意见。

## 不同稿件中的短评

> Eq. (4) downweights patches with no close match. What happens to sharp details that appear only once, such as a house number?

> Both matchers rank patches by cosine similarity. Is the new step the way the matches are combined?

> The weights in Fig. 6 peak along edges. A contrast detector could produce a similar pattern without estimating blur.

> Does the timing in Table 4 include alignment?

如果唯一疑问是图文出入，直接点明即可。

> Fig. 3 places normalization before fusion. Eq. (5) gives the opposite order.

## 复审

> 2. The reply explains why the gate favors bright regions. How does it handle saturated highlights?

若已解决，可以只写一句。

> The revised protocol makes clear that the split precedes cropping. This resolves my concern.
