# 状态转移模型

## Preliminary Model
### Notations
首先引入概念：native speakers和non-native speakers，并将它俩的之间的状态转移作为切入点
### General Assumptions
1. **基于引入的两个人群的概念，设定两个概念本身的基本条件：**
* Speakers are categorized into two groups: **native speakers** and **non-native speakers**\

As for **native speakers:**
* The number of native speakers only **increases** out of **natural birth**, and all newborn babies remain native speakers at the year of their birth (Leaving out rare cases of prodigies who can instantly learn to speak foreign languages); The number of native speakers is only **reduced** by **death** (Leaving out rare cases of postnatal first language disability)
* Native speakers of a certain language cannot be converted to non-native speakers of this language, but can become non-native speakers of other languages

As for **native speakers:**
* The number of non-native speakers only **increases** out of **postnatal learning**, and only **decreases** due to **death** (Leaving out rare cases of forgetting learnt foreign languages)
* Non-native speakers of a certain language cannot be converted to native speakers of this language, but can become non-native speakers of other languages
* Once an individual has mastered a new language, he becomes a non-native speaker of this language, while remaining all previous identities

排除特殊情况：
* No radical and unpredicted events will occur, causing utter shifting in the population structure.

2. 在两个人群概念的基础上，为建立状态转移模型，提出两个概念之间的转移的条件关系：
*  Based on the relationship of families, we assume that new native speakers can only be given birth to by native speakers or non-native speakers of the same language (Leaving out refugees, asylum seekers etc.)

**综上所述，状态转移有几种情况：**
* 出生（none->native speaker）
* 死亡（native/non-native speaker->none）
* 学习（native/non-native speaker of A->non-native speaker of B）

### N=2 Model
根据上述可以发生状态转移的几种情况，建立状态转移模型，先绘制出状态转移图：\
![屏幕截图 2022-01-11 232354.png](https://s2.loli.net/2022/01/11/vlGNcY5ZsT2U7Fr.png)\
其中：
* Y_1，Y_2：the number of native speakers of language 1 and 2
* y_1，y_2：the number of non-native speakers of language 1 and 2
* α_11，α_22：the annual birth rate of native speakers of language 1 and 2
* β_11，β_22：the annual death rate of native speakers of language 1 and 2
* β_33，β_44：the annual death rate of non-native speakers of language 1 and 2
* α_13，α_24：the ratio of non-native speakers of language 1(2) giving birth to native speakers of language 1(2)
* γ_41，γ_32：the ratio of native speakers of language 1(2) learn to speak 2(1)


