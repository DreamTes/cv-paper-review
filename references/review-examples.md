# 英文审稿示例

以下为虚构的独立情境。只借鉴如何选取事实、展开理由和结束段落。不要借用数字、对象、结论或固定顺序。

## 初审中的长短取舍

> The proposed super-resolution method gives more weight to patches that recur elsewhere in the image. The gains on repetitive textures are convincing. I am less convinced by the claim that the same rule helps recover isolated details.
>
> 1. Consider a small house number on an otherwise blank wall. Even in a sharp photograph, the digits may have few matches elsewhere in the image. How does the confidence rule in Eq. (4) distinguish a rare but reliable detail from noise?
>
> 2. The ablation in Table 3 drops the refinement block along with the confidence predictor. The loss in PSNR could therefore reflect the removal of either component.
>
> 3. Is the patch search included in the 28 ms reported in Table 4?
>
> 4. The caption of Fig. 6 describes the inputs as real photographs, whereas Section IV attributes the blur in these examples to the synthetic kernels used for training. Was the blur captured or simulated?

## 同一个技术点，不同的写作任务

表中给的是运算量。若只缺计量单位，问题到这里就问完了。

> Is the cost in Table 5 for one view or the full light field?

若表注明确写了单视角，再问单位就重复了。只在全文用这个数字支撑完整推理开销时继续。

> Table 5 counts operations for a single view. The timing in Section V covers the entire light field, including alignment. How much of the reported per-view saving carries over to the full reconstruction?

## 从修改方案回到问题

若两个模型共享骨干但训练数据不同，审稿人可以在内部想象同一训练集上的对照。正文只需点出归因疑问。

> The new decoder was trained on twice as many images as the baseline. How much of the reported gain can be attributed to the decoder itself?

若只是计量口径对不上，直接问差额的来源。

> The two branches in Fig. 3 account for 0.8 M of the 1.2 M parameters in Table 2. Where do the remaining 0.4 M parameters come from?

## 单条判断也可以独立成立

> Multiplying the offsets by a positive scalar preserves their direction. A sampling point can still move past the boundary. Eq. (6) alone gives no guarantee of better alignment.

> All four variants in Table 2 use the same pretrained encoder. The comparison tells us little about the contribution of pretraining.

## 复审时只写还需要处理的事

> The reply to Comment 3 shows little difference between the two pooling rules with the encoder fixed. Why does Section IV still attribute most of the gain in Table 7 to pooling?

> Are two crops of the same source ever assigned to different folds? The revised paragraph specifies how images are sampled within a fold but leaves the order of cropping and splitting open.

已解决时可以在这里结束。

> Section IV now makes clear that the split precedes cropping. This resolves my concern.

## 只润色时先找可以删掉的部分

原稿要求作者解释一个条件下的结果，不能把请求扩大成重新训练。

> It would be helpful if the authors could provide a further explanation of why the gain is observed only at ×4 in Table 8. Such an explanation would help readers better understand the effect of scale.

保留问题、倍率和位置。

> Why does the gain in Table 8 appear only at ×4?
