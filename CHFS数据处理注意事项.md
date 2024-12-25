# 1 数据存储
中国家庭金融调查数据存储在 3 个数据集里面。
1. 数据集文件名中含有 **hh** ，代表问卷中家庭部分的数据，例如：资产与负债，家庭的支出与收入，金融知识、基层治理与主观评价等；
2. 数据集文件名中含有 **ind** ，代表问卷中个人部分的数据，例如：人口统计特征（部分个人工作及收入信息，保险与保障，家庭成员教育等；
3. 数据集文件名中含有 **master** ，代表是地区数据，具体包括调查的省份信息和每次调查数据的权重变量。

# 2 截尾处理
根据统计法规定，为保护受访者隐私，我们对收入和资产的极值进行了截尾处理。将收入或资产超过某一规定值的样本替换为该规定值，并同时给出一个截尾处理的哑变量，命名规则为变量名加上前缀 **censor_**，即 **censor_varname** 。例如，我们将 2011 年 家庭金融调查数据的年收入（ hh_income ）在 300 万以上的替换为 300 万，并同时给出一个哑变量
censor_hh_income ， 0 表示未进行处理， 1 表示进行了截尾处理。

# 3 Region 变量
**早先版本**
|  变量名称  |  变量取值  | 变量取值含义 | 补充说明 |
|--------|--------|------------|---------|
| hhead |  0  | 非户主 | 在ind数据集中 |
| hhead |  1  |  户主 | 在master数据集中 |
| rural | 0 | 城镇 | 在master数据集中 |
| rural | 1 | 农村 | 在master数据集中 |
| region | 1 | 东部 | 北京、天津、河北、辽宁、上海、江苏、浙江、福建、山东、广东、海南  |
| region | 2 | 中部 | 山西、吉林、黑龙江、安徽、江西、河南、湖北、湖南 |
| region | 3 | 西部 | 内蒙、广西、重庆、四川、贵州、云南、陕西、甘肃、青海、宁夏 |

**最近版本**

|  变量名称  |  变量取值  | 变量取值含义 | 补充说明 |
|--------|--------|------------|---------|
| hhead |  0  | 非户主 | 在ind数据集中 |
| hhead |  1  |  户主 | 在master数据集中 |
| rural | 0 | 城镇 | 在master数据集中 |
| rural | 1 | 农村 | 在master数据集中 |
| region | 1 | 东部 | 北京、天津、河北、上海、江苏、浙江、福建、山东、广东、海南  |
| region | 2 | 中部 | 山西、安徽、江西、河南、湖北、湖南 |
| region | 3 | 西部 | 内蒙、广西、重庆、四川、贵州、云南、陕西、甘肃、青海、宁夏 |
| region | 4 | 东北 | 黑龙江、辽宁、吉林 |

# 4 使用及引证数据的要求与规范
用户在任何基于中国家庭金融调查数据产生的中文研究成果均包括以下表述或类似表述声明：本研究使用的数据来自西南财经大学中国家庭金融调查与研究中心组织管理的“中国家庭金融调查”项目（CHFS）。同时引用以下一篇或多篇文献：

（1）甘犁，吴雨，何青，何欣，弋代春著，中国家庭金融研究（2016）[M].成都：西南财经大学出版社.2019.

（2）甘犁，尹志超，谭继军著.中国家庭金融调查报告2014[M].成都：西南财经大学出版社.2015.

（3）甘犁，尹志超，贾男，徐舒，马双著.中国家庭金融调查报告 2012[M].成都：西南财经大学出版社.2012.

（4）甘犁,尹志超,贾男,徐舒,马双.中国家庭资产状况及住房需求分析[J].金融研究,2013(04):1-14.

用户在任何基于中国家庭金融调查数据产生的英文研究成果均包括以下表述或类似表述声明：The data used in this study is from the China Household Financial Survey Project (CHFS) organized and managed by China Household Financial Survey and Research Center, Southwestern University of Finance and Economics。同时引用以下一篇或多篇文献：

（1）Li Gan, Zhichao Yin, Jijun Tan, Report on the Development of Household Finance in Rural China?2014, Springer, 2014.

（2）Li Gan, Zhichao Yin, Nan Jia, Shu Xu, Shuang Ma, Lu Zheng, Data you need to know about China：Research Report of China Household Finance Survey?2012, Springer, 2013.

# 5 金融资产fina_asset
金融资产与非金融资产， 金融资产包括社保账户余额、存款、现金、股票、基金、理财、债券、衍生品、非人民币资产、黄金、其他金融资产、借出款。

**金融资产**=社保账户余额<sup>ind</sup>+存款余额<sup>hh</sup>+现金<sup>hh</sup>+股票市值<sup>hh</sup>+债券价值<sup>hh</sup>+基金价值<sup>hh</sup>+衍生品市值<sup>hh</sup>+理财产品价值<sup>hh</sup>+非人民币资产<sup>hh</sup>+黄金价值<sup>hh</sup>+其他金融资产<sup>hh</sup>+借出款<sup>hh</sup>

**存款余额**=活期账户余额<sup>hh</sup>+股票账户现金余额<sup>hh</sup>+定期账户余额<sup>hh</sup>

**社保账户余额**=养老金账户余额<sup>ind</sup>+企业年金余额<sup>ind</sup>+医疗保险账户余额<sup>ind</sup>+公积金账户余额<sup>ind</sup>

**理财产品价值**=金融理财产品价值<sup>hh</sup>+互联网理财产品价值<sup>hh</sup>

**股票市值**=公开市场股票市值<sup>hh</sup>+非公开市场股票市值<sup>hh</sup>

# 6 插值变量
CHFS在计算综合变量（收入、消费、资产、负债）时，若原始变量有对应的插值变量（后缀_imp显示），则选择插值后的变量进行计算，插值相关的进一步说明参见《2019年中国家庭金融调查数据变量说明》。

# 7 金融资产具体分类
**金融资产**=社保账户余额<sup>ind</sup>+存款余额<sup>hh</sup>+现金<sup>hh</sup>+股票市值<sup>hh</sup>+债券价值<sup>hh</sup>+基金价值<sup>hh</sup>+衍生品市值<sup>hh</sup>+理财产品价值<sup>hh</sup>+非人民币资产<sup>hh</sup>+黄金价值<sup>hh</sup>+其他金融资产<sup>hh</sup>+借出款<sup>hh</sup>
## 是否持有

## 持有量


*[数据下载入口](https://chfs.swufe.edu.cn)，**网页右上角**。

