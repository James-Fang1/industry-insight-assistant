# 严谨度档位规则（内部沉淀 · 不公开）

> ⚠️ 本文档为 `industry-insight-assistant` 的核心调优资产，**不进入发布包**。

---

## 一、`rigor_level` 三档阈值表

| 档位 | 要求 | 失败处理 |
|---|---|---|
| `high` | 每条事件 ≥ **3 个不同主域**来源交叉验证 | 不满足 → 剔除，或降级标记为"上下文事件" |
| `medium` | 每条事件 ≥ **2 个不同主域** | 不满足 → 剔除或降级 |
| `light` | 每条事件 ≥ **1 个明确来源** | 不满足 → 剔除 |

### 通用禁止

- ❌ 把同一来源的多篇报道当作独立来源
- ❌ 不同域名但同一通稿（转载 / 同步发布）算 1 源
- ❌ 同一主域的不同子域算 1 源（**最容易出错的地方**）

---

## 二、同主域归一规则（强制）

判断"独立来源"以**主域名**为单位，而非完整 host。常见归并示例：

| 多个 host | 归并为 | 说明 |
|---|---|---|
| `sina.com.cn` / `sina.cn` / `k.sina.cn` / `news.sina.com.cn` / `finance.sina.com.cn` | **sina** | 新浪集团门户系 |
| `eastmoney.com` / `quote.eastmoney.com` / `data.eastmoney.com` | **eastmoney** | 东方财富系 |
| `qq.com` / `news.qq.com` / `finance.qq.com` | **qq** | 腾讯门户系 |
| `163.com` / `money.163.com` / `auto.163.com` | **163** | 网易门户系 |
| `sohu.com` / `business.sohu.com` | **sohu** | 搜狐门户系 |
| `ifeng.com` / `finance.ifeng.com` / `house.ifeng.com` | **ifeng** | 凤凰网系 |
| `stcn.com` / `news.stcn.com`（证券时报）与 `sina.com.cn` 的同稿转载 | 不同主域，**仍算 2 源**，但需确认非同篇通稿 |

### 主域判断方法

取域名倒数两段（如 `sina.com.cn` 取 `sina.com.cn` 作主域，`k.sina.cn` 取 `sina.cn`，二者再做集团等价判断归并为 `sina`）。

---

## 三、Header 副标题与 `stat-pill` 计数规则

Header 副标题与 `stat-pill` 中的「覆盖 K 个域名」**必须按主域合并后计数**，禁止用子域数量虚高来源多样性。

**底线**：一个"覆盖 19 个域名"但实际只有 11 个独立主体的简报，等同于给读者虚假信号。这是简报专业度的硬底线。

---

## 四、降级与"上下文事件"标记

当某条事件未达档位阈值但仍具备参考价值时：

- 不直接剔除，降级为"上下文事件"
- 卡片右上角加灰小字"⚠️ 上下文事件"
- `process_log` 标注降级原因（`[源数 1 < 阈值 2 · 降级保留]`）
- HTML `stat-pill` 不计入"已验 X 源"主统计

降级机制的存在是为避免硬性剔除导致信息断流，但**绝不能成为虚高严谨度的借口**。
