# 拓扑排序模板：可复制的 Python Kahn's 算法（附赠环检测、Course Schedule I 和 II 详解，以及大多数指南都会遗漏的 Bug）

这里提供一个 Python 编写的 Kahn's 算法拓扑排序模板。它接收一个邻接表（adjacency dict），按依赖顺序返回每个节点，如果图中有环则返回 `None`。算法运行时间为 O(V + E) 的时间和空间复杂度，且环检测无需额外成本：同一次处理既会给出排序，也会告诉你排序是否无法实现。在下文中，你将获得完整的模板，逐行解析为什么有两个细节容易出错，将 LeetCode 的 Course Schedule I 和 II 作为简短的重写方案进行讲解，包含一种不会导致测试不稳定的方法，以及变体和易错点清单。

> **快速选择：** 如果你正在准备面试，并且需要更多此类模板，AlgoMonster 以模式优先的课程教授了大约 48 个可重用模板，并配有决策流程图，速度训练（Speedrun）用于测试记忆。在 2026 年 10 月查看时，Pro 每年（Pro-Yearly）费用为 99 美元，Pro 终身（Pro-Lifetime）费用为 189 美元；价格会随促销浮动，因此请以方案页面为准。👉 [Check AlgoMonster Pro's current plans and price](https://algo.monster/subscribe?fpr=li69)

## 模板

图被建模为邻接表：一个字典，将每个节点映射到它指向的节点列表。边 `u -> v` 表示“u 在 v 之前”。该算法为每个节点维护一个入度（in-degree），即指向该节点的边的数量。

python
from collections import deque

def topo_sort(graph: dict) -> list | None:
    """A topological ordering of ``graph``, or ``None`` if it contains a cycle."""
    indegree = {node: 0 for node in graph}
    for node in graph:
        for neighbor in graph[node]:
            # A neighbor that never appears as a key (a pure sink) still needs an entry.
            indegree[neighbor] = indegree.get(neighbor, 0) + 1

    queue = deque(node for node, degree in indegree.items() if degree == 0)
    order = []
    while queue:
        node = queue.popleft()
        order.append(node)
        for neighbor in graph.get(node, ()):
            indegree[neighbor] -= 1
            if indegree[neighbor] == 0:
                queue.append(neighbor)

    return order if len(order) == len(indegree) else None


整个算法取决于每个节点的一个数值：其入度。入度为 0 意味着没有未满足的依赖，因此该节点可以安全地放入排序结果中。你首先将每个这样的节点放入队列，然后在每次放置一个节点时，通过递减邻居的入度来“移除”该节点。任何降到 0 的邻居都刚刚满足最后一个前置条件，从而加入队列。

有两个小细节容易出错，而且非常类似的文章通常不会解释它们：

1. **入度（in-degree）初始化使用 `indegree.get(neighbor, 0) + 1`。** 只作为邻居出现而从未作为字典键出现的节点（没有出边的纯接收节点）仍然需要入度条目。如果没有 `.get`，递减步骤会在该节点上触发 `KeyError`。
2. **读取邻居使用 `graph.get(node, ())`。** 同样的原因，体现在出边方向：没有出边的接收节点在字典中没有键，使用普通索引读取 `graph[node]` 会导致程序崩溃。

这两行是模板中最容易引发运行时异常的地方，也是面试官最常质疑的地方。记下它们。

## 为什么环检测无需额外成本

循环节点永远不会达到入度 0。循环中的每个节点都在等待下一个节点，因此没有一个节点会满足所有前置条件，也没有一个会进入队列。当主循环结束时，你只需将 `len(order)` 与节点总数进行比较。如果数量不够，说明有节点卡住了，答案为“不存在有效排序”。这就是为什么返回类型是 `list | None` 而不是普通的列表：`None` 是“无解”的真实信号，而同一个 O(V + E) 处理过程在不增加额外代码的情况下同时完成了排序和环检测。

## Course Schedule (LeetCode 207)

> 你有 `num_courses` 门课程，编号为 `0` 到 `num_courses - 1`，以及一个先修课程对列表 `[course, needs]`，表示你必须先修 `needs` 才能修 `course`。返回你能否修完每一门课程。

这本质上是套了外衣的环问题。你能在课程 A 需要 B 且 B 需要 A 的情况下完成学业吗？不能。布尔答案正是 `len(order) == num_courses`，因此 Course Schedule 其实就是 Course Schedule II，只是丢弃了排序。由于你只需要一个计数，使用一个 `taken` 整数即可，不需要 `order` 列表。

python
def can_finish(num_courses: int, prerequisites: list[list[int]]) -> bool:
    graph: dict[int, list[int]] = {course: [] for course in range(num_courses)}
    indegree = [0] * num_courses
    for course, needs in prerequisites:
        graph[needs].append(course)
        indegree[course] += 1

    queue = deque(c for c in range(num_courses) if indegree[c] == 0)
    taken = 0
    while queue:
        course = queue.popleft()
        taken += 1
        for nxt in graph[course]:
            indegree[nxt] -= 1
            if indegree[nxt] == 0:
                queue.append(nxt)

    return taken == num_courses


方向很重要，也是经典的错误来源。`[course, needs]` 对对应于一条边 `needs -> course`，因为 `needs` 先发生，所以你将 `course` 追加到 `graph[needs]` 并增加 `course` 的入度。由于课程是密集范围 `0..num_courses - 1`，使用按课程编号索引的普通 `indegree` 列表会比模板的字典更快，并且完全避开了接收节点键（sink-key）的问题：每门课程已经有一个条目。

自环情况（`[0, 0]`）自动处理。课程 0 指向自己，因此其入度从 1 开始，永远不会进入队列，`taken` 保持为 0，函数返回 `False`。没有任何特殊的代码分支。

## Course Schedule II (LeetCode 210)

> 相同的设置，但现在返回一个实际可以学习所有课程的顺序。如果不存在有效排序，返回一个空列表 `[]`。

问题 1 问“是否可能？”；问题 2 问“怎么做？”。使用相同的 Kahn 处理过程，将每次放置收集到 `order` 列表中而不是计数，最后一行做所有区分：

python
return order if len(order) == num_courses else []


当存在环时，`order` 仅包含你能够放置的节点，少于 `num_courses` 个。丢弃它并返回 `[]`。在这里返回部分排序是一个 Bug：那部分不是有效的时间表，只是那些没有陷入循环的节点列表。空列表才是诚实的答案。

## 如何测试拓扑排序而不写出脆弱的测试

拓扑排序通常不是唯一的。具有两个独立路径汇合的菱形图有几个同样有效的顺序，因此断言一个精确的列表会导致你的测试间歇性失败。检查该属性的测试在正确的排序上可以通过，而在错误或截断的排序上会失败：

python
def _is_valid_order(num_courses, prerequisites, order):
    if len(order) != num_courses or set(order) != set(range(num_courses)):
        return False
    position = {course: i for i, course in enumerate(order)}
    for course, needs in prerequisites:
        if position[needs] >= position[course]:
            return False
    return True


该辅助函数记录每门课程在返回顺序中的位置，然后检查对于每一对课程，`needs` 是否位于比 `course` 更低的索引处。它接受任何正确的顺序并拒绝缺失课程或违反先决条件的顺序。

用精确断言固定的一个例外：简单的链 `[[1, 0]]` 只有一个有效顺序，`[0, 1]`，所以你可以固定它。

两个真正检测到环检测的测试是三节点循环（不仅仅是明显的两节点交换）和自环。只检查两节点交换的解法在简单测试中会顺利通过，但在这些测试中会失败。

## 变体和易错点

- **在构建邻接表之前固定边的方向。** 决定 `(a, b)` 是指 `a -> b` 还是 `b -> a`，然后一致地构建。大多数失败的提交死在了这一行，而不是队列逻辑中。
- **想要字典序最小的有效顺序？** 将 `deque` 换成堆（`heap`）。每一步选取最小的可用节点，而不是任意一个可用节点。
- **三色 DFS 变体存在且仅用于有向图。** 将节点着色为 WHITE、GRAY、BLACK；在搜索中遇到 GRAY 节点意味着后向边（back edge），即有环。无向图的环检测使用不同的测试（父节点检查或并查集），所以在无向图中使用三色 DFS 本身就是一个 Bug。
- **Alien Dictionary 有一个陷阱。** 相邻单词之间第一个不同的字符构建边，当它们不同时停止扫描。像 `abc` 出现在 `ab` 之前的这种情况是非法输入，而不是一条边。
- **有向无环图（DAG）上的 DP 和最长路径问题按拓扑顺序处理**，这就是为什么这种模式出现得比 “sort” 标签所暗示的要频繁得多。
- 对于 C++ 读者：Boost Graph Library 的 `topological_sort` 是基于 DFS 的，并将其输出为**反向**拓扑顺序，所以当你使用它时需要对结果进行反转。非 DAG 输入会引发 `not_a_dag` 异常。

## 基于此模板需练习的问题

| 问题 | 难度 | 练习内容 |
| --- | --- | --- |
| 207. Course Schedule | 中等 | 循环检测（布尔答案） |
| 210. Course Schedule II | 中等 | 返回实际排序 |
| 802. Find Eventual Safe States | 中等 | 通过终止节点上的拓扑逻辑进行反向推理 |
| 310. Minimum Height Trees | 中等 | 逐层剥离叶子节点，再次使用入度 |
| 329. Longest Increasing Path in a Matrix | 困难 | 矩阵 DAG 上的记忆化 + 拓扑排序 |
| 797. All Paths From Source to Target | 中等 | 无环图上的 DAG 遍历 |

## 当仅靠模板不够用时

模板让你能通过 Course Schedule 类的问题，但面试准备中更难的部分是理解哪个*模式*适用于你没有见过的问题。这正是 AlgoMonster 的核心所在：大约 48 个模板的库，决策流程图将任何新问题映射到一个模式，300 个教授这些模式而不是死记硬背的精选问题集，速度训练（Speedrun）用于在面试官面前检查回忆，以及 AI 助手和 Discord 社区。Pro 访问权限还捆绑了低级设计（Low-Level Design）、LLM 基础（LLM Fundamentals）、智能体工作流（Agentic Workflows）课程和公司题库，所有内容在你购买后立即可用，无需等待。

方案如下，正如 2026 年 10 月的价格检查中所述：

| 方案 | 价格 | 计费 | 包含内容 | 链接 |
| --- | --- | --- | --- | --- |
| Free | $0 | n/a | 入门级，可在付费前试用平台 | [Try the free tier](https://algo.monster/subscribe?fpr=li69) |
| Pro-Yearly | $99（促销时已展示） | 每年，自动续订 | 所有 Pro 内容：模式、流程图、题库、AI 面试练习、低级设计（Low-Level Design）、LLM 和智能体课程 | [Open Pro-Yearly](https://algo.monster/subscribe?fpr=li69) |
| Pro-Lifetime | $189（促销时已展示） | 一次性付款 | 与 Pro-Yearly 相同，包含免费更新，无续订 | [Open Pro-Lifetime](https://algo.monster/subscribe?fpr=li69) |

购买前需要注意三个注意事项，值得花 30 秒阅读：

- **没有按月付费的方案。** 完全访问权限意味着至少需要提前支付一年费用。
- **价格随促销活动波动。** AlgoMonster 自身的页面在某一点上显示了 120 美元的年度价格，而其定价页面显示为 99 美元，且 2026 年 3 月的第三方细分列出同一方案的价格要高得多。将自己看到的任何价格视为当天的价格，并且已显示的促销价格没有公开的截止日期。
- **计费是该产品最薄弱的部分。** 2026 年 10 月对条款和条件页面的检查没有发现退款或取消部分，定价页面仅显示“随时取消或升级”。在 AlgoMonster 自己的论坛上，用户报告了意料之外的年度续订，有用户表示取消只能阻止下一个计费周期，而没有退还已扣款项。有用户报告通过发送电子邮件至 `support@algo.monster` 获得了退款；另一人表示该地址从未回复。如果你选择 Pro-Yearly，请在续订日期前设置日历提醒。

不应购买此产品的人群：那些真正想要庞大且近期真实问题库而非模式课程的人，以及那些已经能凭记忆编写 Kahn 算法且只是临时准备一场面试的人。对于这类读者来说，年度方案很难物有所值；终身方案只有在打算进行多轮准备时才合理。合作伙伴开发的课程（如 Quant SWE 面试准备）是单独出售的，因此请勿将其计入基础价格。

## 最终建议

你需要一份可运行的排序，而不仅仅是复制代码：本文中的模板加上两个 Course Schedule 重写方案就足够了，并且没有订阅可以改善这一点。如果你正在系统性准备面试，并希望这些模板能延伸到二分查找（binary search）、动态规划（DP）、图（graphs）和其他部分，Pro 方案是合理的方案：大多数-reader 选择是终身版本，价格为 189 美元（2026 年 10 月），因为它完全避免了续订问题，而年度版本仅在将价格差额视为一次性实验成本时才有意义。无论哪种方式，请在结账时再次检查显示的价格，如果按年计费，请设置该提醒。👉 [See AlgoMonster's current plans and pricing](https://algo.monster?fpr=li69)
