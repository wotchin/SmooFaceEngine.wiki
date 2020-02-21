1. P19: 公式错误。2范数公式中缺少平方根，应该改作如 6) 中p范数的形式（将p替换成2）
2. P47: 图示错误。图3-8中5*5方格中第2行第2列中的数值3应该改作2,感谢 [@SangYC 的反馈](https://github.com/wotchin/SmooFaceEngine/issues/2)
3. P27: 公式书写错误。原文是“我们注意到，最大化1/||w||2与最小化1/(2||w||2)是等价的”，应该将1/(2||w||2)中的||w||2写到分子的位置上。感谢[@CWBARSA的反馈](https://github.com/wotchin/SmooFaceEngine/issues/4)
4. P110: 描述错误。分类类别Ｃ应该为４，书中写为３. 感谢[@lansexinhu的反馈](https://github.com/wotchin/SmooFaceEngine/issues/6)
5. 代码清单4-15: 最后一行代码的变量名写错，应为 cv2.imwrite('dst.jpg', rotated_img)
6. 代码清单5-5：model.layer[output_layer]应该改成model.layer[output_layer_index]与参数列表一致。感谢 [@btlgrm的反馈](https://github.com/wotchin/SmooFaceEngine/issues/13); 本页下面：载入模型文件时，调用函数 get_feature_function()时，参数应为 output_layer_index=7, 而非output_layer. 感谢[@AIWeiJT 的反馈](https://github.com/wotchin/SmooFaceEngine/issues/15)
7. P26: 支持向量机的公式错误。应为∨yi = -1. 详见[ISSUE16](https://github.com/wotchin/SmooFaceEngine/issues/16), 感谢 @chaotianjiao 的反馈.