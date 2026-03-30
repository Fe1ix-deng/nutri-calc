# NutriCalc · 个人饮食计划计算器

> 输入身体数据，自动生成专属宏量目标与每日餐单模板。

**[🚀 在线体验 →](https://your-username.github.io/nutri-calc/)**

---

## 功能

- 输入**体重 / 身高 / 年龄 / 性别 / 体脂率**（体脂率选填）
- 选择**活动水平**（5 档）
- 选择**训练目标**：减脂 / 身体重组 / 维持 / 增肌
- 自动计算 **BMR → TDEE → 目标热量 → 蛋白质 / 碳水 / 脂肪**
- 生成**训练日 vs 休息日**碳水循环方案
- 生成**4 餐具体餐单模板**（含食材克重）
- 单页 HTML，无需服务器，**完全离线可用**

## 计算逻辑

| 步骤 | 方法 |
|------|------|
| BMR | Mifflin-St Jeor 公式 |
| TDEE | BMR × 活动系数（1.2 – 1.9） |
| 目标热量 | TDEE × 目标系数（减脂 0.82 / 重组 1.0 / 增肌 1.12） |
| 蛋白质 | 2.0–2.4 g × 瘦体重（或体重） |
| 脂肪 | 目标热量 × 28–30% |
| 碳水 | 剩余热量 ÷ 4 |

## 快速部署到 GitHub Pages

```bash
# 1. Fork 或 clone 本仓库
git clone https://github.com/your-username/nutri-calc.git
cd nutri-calc

# 2. 直接推送（index.html 即主页面）
git add .
git commit -m "init"
git push origin main

# 3. 在 GitHub 仓库 Settings → Pages → Source 选 main 分支根目录
# 几分钟后访问 https://your-username.github.io/nutri-calc/
```

## 本地运行

直接在浏览器打开 `index.html` 即可，无需任何依赖或构建步骤。

## 自定义

所有逻辑在 `index.html` 单文件内，关键变量：

```js
// 修改目标热量系数
const goalMeta = {
  cut:    { mult: 0.82, proteinFactor: 2.4 },  // 减脂
  recomp: { mult: 1.00, proteinFactor: 2.2 },  // 重组
  bulk:   { mult: 1.12, proteinFactor: 2.0 },  // 增肌
};
```

## 声明

本工具仅供参考，不构成医疗或营养建议。极端饮食方案请咨询专业人士。

## License

MIT
