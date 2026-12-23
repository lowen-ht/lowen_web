# 承重术语表（第 1–4 章种子表）

用法：**这是种子表，后续每章追加。** 每节只取 3–5 条讲，其余生词一律标"跳过"。
每条四件套：书中原句（≤1 句）/ 白话 / 最小例子 / 只差一点就不成立的反例。
页码为书页码（PDF = 书页 + 15）。引号内为原文；拿不准的地方会标「待核」。

**承重词**：塌了整段就崩，必须四件套。**装饰词**：`gamut`、`pristine`、`intricate`、`contra dance`、`frieze` 这类，跳过不查。

速查：group · action · rule/axiom · reversible · deterministic · sequence · generator · configuration ｜ Cayley diagram · node · arrow · path · complete · structure · Klein 4-group ｜ symmetry · part · symmetry group · isomorphic ｜ diagram of actions · multiplication table · multiplication · element · binary operation · associative · identity · inverse · abelian

---

## 第 1 章

### 1. group 群（非正式定义，p7）
- **原句**："A group is a system or collection of actions satisfying Rules 1.5 through 1.8."
- **白话**：一整套动作，满足四条规则（清单固定 / 可逆 / 确定 / 可任意串接）。
- **最小例**：矩形谜题（水平翻、垂直翻）= 4 个动作的群 V₄。
- **反例**：动作表里加入"把矩形撕掉"——做一次就没有后续动作，Rule 1.8 塌，不成群（p15 原话即此意）。

### 2. action 动作（p6）
- **原句**："There is a predefined list of actions that never changes."（Rule 1.5）
- **白话**：你对物体做的那一下"操作"，不是物体当前的样子。
- **最小例**：把纸水平翻过来。
- **反例**：把"魔方已经复原的状态"叫 action——那是状态（configuration），不是动作。

### 3. rule / axiom 规则（p6）
- **原句**："The mathematical term for such rules is axioms, but I will call them rules as long as our discussion remains informal."
- **白话**：不是"发现的真理"，是我们先定下的准入门槛；符合的才归本课程研究。
- **最小例**：四条 Rule 1.5–1.8 就是群的门槛。
- **反例**：只满足 1.5–1.7 而缺 1.8 的情形——四条不全，就不叫群（Exercises 1.10–1.12 专门造这种情形）。

### 4. reversible 可逆（p6）
- **原句**："Every action is reversible."（Rule 1.6）
- **白话**：做了能原路退回"什么都没做"。
- **最小例**：顺时针 90°，再逆时针 90°（等于再顺时针转三次），就回到原位。
- **反例**：五颗弹珠，只许"从左口袋移到右口袋"、不许移回（Exercise 1.3）——不可逆。

### 5. deterministic 确定的（p5）
- **原句**："An action whose outcome can be determined in advance, free from influences that are random or uncertain, is called deterministic."
- **白话**：做之前就知道结果，不看运气也不看手艺。
- **最小例**：转魔方某一面 90°，结果唯一。
- **反例**：掷骰子决定转哪一面——结果不由你选的动作决定。

### 6. sequence 序列（p6）
- **原句**："Any sequence of consecutive actions is also an action."（Rule 1.8）
- **白话**：连着做的一串动作，整体也算一个新动作。
- **最小例**：前转 90° 做两次 = "前转 180°"这个新动作。
- **反例**：只承认六个单步、不承认串接——群立刻退化成一个 6 条的清单，组合全失效。

### 7. generator 生成元（p15）
- **原句**："They are the group's generators, and our map will show how they generate the group."
- **白话**：你手上那少数几个基本动作；其余动作都由它们串出来。
- **最小例**：矩形谜题的 h、v 两个生成元生成 4 个元素。
- **反例**：把"什么都不做"当生成元：Cayley 图上箭头全指回自己，走不出新节点。

### 8. configuration 构型 / 状态（p4）
- **原句**："By combining these six moves, players can explore the full (enormous) gamut of cube configurations."
- **白话**：动作做完之后，物体当前长什么样。
- **最小例**：矩形编号 1-2-3-4 的四种朝向。
- **反例**："把矩形挪到桌角"也是一种摆放，但不进图——地图只收录被允许动作能走到的状态（第 2 章建图的规则）。

---

## 第 2 章

### 9. Cayley diagram 凯莱图（p18）
- **原句**："Maps like Figure 2.7 are called Cayley diagrams, after their inventor, Arthur Cayley, a nineteenth century British mathematician."
- **白话**：把群画成一张地图：点 = 状态，箭头 = 生成元。
- **最小例**：矩形谜题的四节点图（Fig 2.7）。
- **反例**：只画了水平翻的 Fig 2.4——那只是"部分地图"，不是完整 Cayley 图。

### 10. node 节点（p20）
- **原句**："So let's replace each rectangle in Figure 2.7 with something purely meaningless, a spot we will call a node."
- **白话**：图上的一个点，代表一个动作（或一个状态），不画它长什么样。
- **最小例**：Fig 2.9 的四个点。
- **反例**：节点上还画着矩形——那是"构型图"，不是抽象后的群图。

### 11. arrow 箭头（p20）
- **原句**："we can simplify even further by removing the arrowheads, since all arrows point in both directions anyway"
- **白话**：连接线，颜色/线型区分是哪个生成元；因为动作都可逆，本书常去掉箭头尖。
- **最小例**：红 = R，蓝 = B（Fig 4.3）。
- **反例**：两个生成元用同一种颜色——分不清这一步走的是哪个动作。

### 12. path 路径（p18）
- **原句**："From the map, you can see that there are two different (short) paths you could follow (up and then left or left and then up)."
- **白话**：图上连着走的一串箭头 = 一串动作 = 群的复合元素。
- **最小例**：先上后左到达复原位。
- **反例**：把"单个箭头"叫 path——那是生成元，不是路径（路径是箭头的序列）。

### 13. complete 完整（p19）
- **原句**："We know our explorations are incomplete if our map fails to answer a question like 'Where does a horizontal flip take me from this location?'"
- **白话**：每个点、每种颜色都画了去处，没有悬而未答的问题。
- **最小例**：Fig 2.7。
- **反例**：每个点都有出边，但有一条"从这儿做 X 到哪"没答案——仍不完整。

### 14. structure 结构（p20）
- **原句**："The important lesson to learn here is that two different groups may have the same structure, and that the Cayley diagrams help us see this."
- **白话**：不算具体名字，只看"谁跟谁怎么连"。
- **最小例**：矩形群与电灯开关群同结构。
- **反例**：元素个数相同就以为同结构——V₄ 与 C₄ 都是 4 个，连法不同。

### 15. Klein 4-group V₄（p20）
- **原句**："This group in Figure 2.9 is called the Klein 4-group."
- **白话**：4 个元素、每个非单位元自逆、任意两个不同元素相乘得第三个。
- **最小例**：{N, h, v, hv}。
- **反例**：把 C₄（转 0°/90°/180°/270°）也叫 V₄——C₄ 有元素阶为 4，V₄ 没有。

---

## 第 3 章

### 16. symmetry 对称（首见 p5，定义句 p25）
- **原句**："We say something is symmetrical when it looks the same from more than one point of view."
- **白话**：换个角度看，还是原来那副样子。
- **最小例**：正方形绕中心转 90°，看不出变化。
- **反例**：长方形转 90° 就变了，它只有 2 重旋转对称，没有 4 重。

### 17. part 部件（p26）
- **原句**："Identify all the parts of the object that are similar, and give each such part a different number."
- **白话**：物体上那些"彼此可以互换"的零件；先编号，才能追踪谁跑到哪。
- **最小例**：矩形四个角编号 1、2、3、4。
- **反例**：四个角不编号——两种翻法看起来都只是"翻过来"，说不出差别。

### 18. symmetry group 对称群（三步法，p26）
- **原句**："The following process extracts from any physical object a group that describes the symmetry in that object."
- **白话**：编号 → 只收"能让物体占据原来那块空间"的手上动作 → 这些动作成群。
- **最小例**：矩形谜题 → V₄。
- **反例**：允许把纸拿起来在空间里随便转（p15 明说这是作弊）——得到的就不是这个物体的对称群。

### 19. isomorphic 同构（p35）
- **原句**："When two groups have the same structure, we say they are isomorphic, a topic we will study in Chapter 8."
- **白话**：两个群名字、来历都不同，但 Cayley 图同形，可以当成同一个群。
- **最小例**：矩形谜题群与两个电灯开关群（p19–20）。
- **反例**：V₄ 与 C₄ 都是 4 个元素，图不同形——不同构（正式判定在第 8 章）。

---

## 第 4 章

### 20. diagram of actions 动作图（p43，Def 4.1）
- **原句**："Let us call the result of such a transformation a diagram of actions."
- **白话**：把节点改标成"到达它要做的动作"，箭头只留颜色，于是图从讲名词变成讲动词。
- **最小例**：Fig 4.3（节点 N、R、B、RB）。
- **反例**：只改了节点标签、箭头标签还留着——Def 4.1 第 (iii) 步没做完。

### 21. multiplication table 乘法表（p45）
- **原句**："Such a table, which shows how every pair of group actions combine, is called a multiplication table."
- **白话**：行是 a、列是 b、格子填 a 之后 b 的结果；它显示**全部**动作，图只显示生成元。
- **最小例**：V₄ 的 4×4 表（Fig 4.6）。
- **反例**：任意填满符号的方阵不是群表：Fig 4.8 两张里只有一张是（判据：结合律 + 每行每列是排列）。

### 22. multiplication 乘法（本书的比喻用法，p45）
- **原句**："we use 'multiplying' metaphorically—we're really combining the actions by doing them sequentially."
- **白话**：ab 读作"先做 a 再做 b"，不是数字相乘（顺序从左到右，别按习惯倒着读）。
- **最小例**：RB = 先红后蓝。
- **反例**：套用数字习惯以为 ab = ba 总成立——S₃ 里 f 与 r 就不交换。

### 23. element 元素（p48）
- **原句**："we'll call the objects in a group the elements of the group."
- **白话**：正式定义里，群里的东西不再叫"动作"，叫元素（集合的成员）。
- **最小例**：V₄ 的 4 个元素 N、R、B、RB。
- **反例**：把"2 个生成元"当"2 个元素"——V₄ 只有 2 个生成元，却有 4 个元素。

### 24. binary operation 二元运算（p48）
- **原句**："Because each of the operations mentioned here combines two things into one, we can more specifically call them binary operations."
- **白话**：正好吃两个元素、吐一个元素的合并方式。
- **最小例**：V₄ 的表：任取两个元素，格子给出第三个。
- **反例**："取逆"只吃一个，是一元运算；a·b·c 是三元的，都不叫 binary。

### 25. associative 结合的（p48–49）
- **原句**："we say that group operations are associative."
- **白话**：括号随便加，不改变结果——"先做 a 再做 (b 然后 c)"与"(a 然后 b) 再做 c"一样。
- **最小例**：(RB)R = R(BR)。
- **反例**：减法 (5−3)−1 ≠ 5−(3−1)（书 p48 就用整数减法说明）。

### 26. identity element 单位元（p50）
- **原句**："This special element of a group is called the identity element."
- **白话**：那个"做了等于没做"的元素，通常写 e（本书早期写 N）。
- **最小例**：V₄ 里的 N：N 乘任何元素等于那个元素。
- **反例**：把"转 90°"当单位元——它要转四次才回原位，不是"什么都不做"。

### 27. inverse 逆元（p50）
- **原句**："If you perform an action and then perform its inverse, the end result is the same as if you had done nothing at all."
- **白话**：能把这一步撤销的那个元素，写 g⁻¹。
- **最小例**：S₃ 里 r 的逆是 r²；V₄ 里每个元素都是自己的逆。
- **反例**：以为"每个元素都自逆"是通例——只有 V₄ 这类才这样，S₃ 的 r 不是。

### 28. abelian / commutative 交换的（p69）
- **原句**："The algebraic way to say this is that a commutes with b, and so abelian groups are often referred to as commutative."
- **白话**：先做谁无所谓，ab = ba。
- **最小例**：V₄、C₄ 都交换。
- **反例**：S₃ 不交换（f 与 r 换序结果不同）；另一个近错：S₃ 里有元素自逆（ff = e），就以为 S₃ 交换——不对。

---

## 后续追加占位（暂不展开，遇到时再补四件套）

`order`（群的大小，p64 首次以 "cyclic group of order 3" 出现）· `subgroup`（Def 6.2, p99）· `coset`（6.4 起, p102）· `index`（Def 6.9, p107）· `normal subgroup`（Def 7.2, p121）· `quotient`（Def 7.5, p132）· `homomorphism`（p157）· `embedding` / `quotient map`（p157）· `kernel`（p166–167）

`well-defined`：本书**未使用**这个词。将来读别的教材遇到，再单独建条。
