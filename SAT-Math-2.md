# 统计和概率类题目
1.
![](https://github.com/terryweijian/terrywei/blob/main/SAT_Math_01.jpg)

Analyze each option:Option A: The points are scattered randomly. There is no clear positive or negative association. So this option is incorrect.Option B: The points do not show a clear increasing or decreasing trend. So this option is incorrect.Option C: The points show a positive association (as d increases, t increases). So this option is incorrect.Option D: The points show a clear negative association. As d increases, t decreases, and the points are closely clustered around a downward - sloping line, indicating a strong negative association.

So this option is correct.
**************************************************
2.
![](https://github.com/terryweijian/terrywei/blob/main/SAT_Math_02.jpg)

明确直方图信息：横坐标是苹果的种子数（3、4、5、6、7、8、9 ），纵坐标是对应种子数的苹果个数。
种子数为3的苹果有2个；种子数为5的苹果有4个；种子数为6的苹果有1个；种子数为7的苹果有2个；种子数为9的苹果有3个（注意图中种子数为4、8的苹果个数为0 ）。

计算种子总数：根据 “种子总数 = 种子数 × 对应苹果个数”，分别计算各类种子数的贡献：种子数3：\(3×2 = 6\)种子数5：\(5×4 = 20\)种子数6：\(6×1 = 6\)种子数7：\(7×2 = 14\)种子数9：\(9×3 = 27\)种子总数为\(6 + 20 + 6 + 14 + 27 = 73\) 。
计算苹果总数：苹果总数为\(2 + 4 + 1 + 2 + 3 = 12\)个（与题目中 “12个苹果” 一致 ）。

计算算术平均数：算术平均数（平均种子数） = 种子总数 ÷ 苹果总数，即\(73÷12\approx 6.08\) 。最接近6 ，所以答案选 C 。

**统计概念背景知识算术平均数（Arithmetic Mean）：**
是一组数据的总和除以数据的个数，反映数据的集中趋势，是最常用的平均指标。公式为
$$\(\bar{x}=\frac{x_{1}f_{1} + x_{2}f_{2}+\cdots + x_{n}f_{n}}{f_{1}+f_{2}+\cdots + f_{n}}\)$$（本题中\(x_i\)是种子数，\(f_i\)是对应种子数的苹果个数 ）。它能综合反映数据的总体水平，但易受极端值影响，不过本题数据无极端值干扰，适合用算术平均数衡量平均种子数。

**直方图（Histogram）：**
是用高度不等的纵向条纹或线段展现数据分布的统计图表，横坐标一般是数据分组（本题是种子数分组 ），纵坐标是频数（本题是对应种子数的苹果个数 ），可直观展示数据在不同区间的分布情况，帮助我们快速获取数据特征，进而计算统计量（如本题的平均数 ）。

3.
![](https://github.com/terryweijian/terrywei/blob/main/SAT_Math_03.jpg)
# 统计数据中均值、中位数和范围的变化

### Step-by-Step Explanation and Answer



1.  **Understand the Statistical Concepts**

*   **Mean**: The mean is the average of a set of numbers. It is calculated by summing all the values and dividing by the number of values. The formula is $\bar{x}=\frac{\sum_{i = 1}^{n}x_{i}}{n}$, where $x_{i}$ are the individual values and $n$ is the number of values.

*   **Median**: The median is the middle value of a data set when the values are arranged in ascending or descending order. If there is an odd number of values, the median is the middle number. If there is an even number of values, the median is the average of the two middle numbers.

*   **Range**: The range is the difference between the maximum and minimum values in a data set. The formula is $Range = Max - Min$.

1.  **Calculate the Original Statistics**

*   **Original Data Set**: 
$8, 9, 9, 9, 10, 10, 11, 11, 12, 12, 12, 12, 13, 13, 13, 14, 14, 15, 15, 16, 24$

*   **Mean**:


    *   Sum of the original data: 
$8 + 9\times3+10\times2 + 11\times2+12\times4+13\times3+14\times2+15\times2+16 + 24$

    *   
$=8 + 27+20 + 22+48+39+28+30+16 + 24$

    *   
$=262$

    *   Number of values 
$n = 21$

    *   Mean
$=\frac{262}{21}\approx12.476$

*   **Median**:


    *   Since there are 
$21$ values (odd number), the median is the 
$11^{th}$ value when arranged in order. The 
$11^{th}$ value is $12$.

*   **Range**:


    *   Maximum value 
$= 24$, minimum value 
$= 8$

    *   Range
$=24 - 8=16$

1.  **Calculate the Statistics After Removing the Outlier (24)**

*   **New Data Set**: 
$8, 9, 9, 9, 10, 10, 11, 11, 12, 12, 12, 12, 13, 13, 13, 14, 14, 15, 15, 16$

*   **Mean**:


    *   Sum of the new data: 
$262- 24=238$

    *   Number of values 
$n = 20$

    *   Mean
$=\frac{238}{20} = 11.9$

    *   Change in mean: 
$12.476-11.9 = 0.576$

*   **Median**:


    *   Since there are 
$20$ values (even number), the median is the average of the 
$10^{th}$ and 
$11^{th}$ values. The 
$10^{th}$ and 
$11^{th}$ values are both 
$12$, so the median is 
$\frac{12 + 12}{2}=12$.

    *   Change in median: 
$12 - 12 = 0$

*   **Range**:


    *   Maximum value 
$= 16$, minimum value 
$= 8$

    *   Range
$=16 - 8 = 8$

    *   Change in range: 
$16-8 = 8$

1.  **Compare the Changes**

*   The mean changes by approximately 
$0.576$, the median changes by 
$0$, and the range changes by 
$8$.

So, the range changes the most. The answer is C.

### Background Knowledge of Statistical Concepts



*   **Mean**: It is a measure of central tendency that is sensitive to extreme values (outliers). An outlier can pull the mean in the direction of the outlier. In this case, the large value of 
$24$ increased the original mean, and removing it decreased the mean.

*   **Median**: It is also a measure of central tendency but is less sensitive to outliers. This is because it only depends on the middle value(s) of the data set. As long as the middle position(s) are not affected by the outlier, the median remains relatively stable. Here, removing the outlier did not change the median since the middle values stayed the same.

*   **Range**: It is a measure of dispersion (spread) of the data. It is highly sensitive to outliers because it is calculated using only the maximum and minimum values. A single extreme value can greatly increase or decrease the range, as seen in this problem where removing the outlier 
$24$ significantly reduced the range.

### 解题步骤及答案



1.  **明确统计概念**

*   **均值（Mean）**：一组数据的平均值，通过所有数据之和除以数据个数得到，公式为
$\bar{x}=\frac{\sum_{i = 1}^{n}x_{i}}{n}$（
$x_i$为数据，
$n$为数据个数 ），受极端值影响大。

*   **中位数（Median）**：将数据排序后，若数据个数为奇数，是中间的数；若为偶数，是中间两个数的平均值，反映数据中间水平，对极端值不敏感。

*   **极差（Range）**：数据集中最大值与最小值的差，公式为
$Range = Max - Min$，体现数据离散程度，极端值会大幅影响它。

1.  **计算原始数据的统计量**

*   **原始数据集**：
$8, 9, 9, 9, 10, 10, 11, 11, 12, 12, 12, 12, 13, 13, 13, 14, 14, 15, 15, 16, 24$

*   **均值**：


    *   求和：
$8 + 9Ã3 + 10Ã2 + 11Ã2 + 12Ã4 + 13Ã3 + 14Ã2 + 15Ã2 + 16 + 24 = 262$

    *   数据个数
$n = 21$，均值
$\frac{262}{21}\approx12.48$

*   **中位数**：


    *   
$21$个数据，排序后第
$11$个是
$12$，故中位数为
$12$。

*   **极差**：


    *   最大值
$24$，最小值
$8$，极差
$24 - 8 = 16$

1.  **计算移除异常值（24）后的统计量**

*   **新数据集**：
$8, 9, 9, 9, 10, 10, 11, 11, 12, 12, 12, 12, 13, 13, 13, 14, 14, 15, 15, 16$

*   **均值**：


    *   求和：
$262 - 24 = 238$

    *   数据个数
$n = 20$，均值
$\frac{238}{20}=11.9$ ，变化量约
$12.48 - 11.9 = 0.58$

*   **中位数**：


    *   
$20$个数据，排序后第
$10$和
$11$个都是
$12$，中位数
$\frac{12 + 12}{2}=12$ ，变化量为
$0$

*   **极差**：


    *   最大值
$16$，最小值
$8$，极差
$16 - 8 = 8$ ，变化量
$16 - 8 = 8$

1.  **比较变化程度**

*   均值变化约
$0.58$，中位数变化
$0$，极差变化
$8$ 。

所以，极差变化最大，答案选 C。

### 统计概念背景知识补充



*   **均值**：反映数据平均水平，易受极端值左右。像本题里
$24$这个极大值，会拉高原始均值，移除后均值降低，体现了对极端值的敏感性。

*   **中位数**：聚焦数据中间位置，不受极端值干扰。只要中间位置数据不变，即便有极端值，中位数也相对稳定，本题移除
$24$后中位数没变化，就体现了这一特点。

*   **极差**：仅由最值决定，极端值对其影响显著。一个极大或极小的异常值，能让极差大幅变动，本题移除
$24$后极差从
$16$骤降到
$8$ ，很好地展示了极差对极端值的高敏感性。