## 使用方法 


```python
python3 .opencode/skills/ui-ux-pro-max/scripts/search.py "<查询>" --design-system -p "项目名"

```

来生成设计系统。

### 说明

- **查询 (query)**: 描述你想要设计的产品/页面的关键词

  示例：`"beauty spa wellness"`、`"saas fintech dashboard"`、`"ecommerce shopping"`

- **项目名 (project name)**: 你正在设计的项目/产品名称（可选）

  示例：`"Serenity Spa"`、`"Finance App"`、`"My Shop"`

**示例命令**：

```bash
# 为美容SPA服务生成设计系统
python3 .opencode/skills/ui-ux-pro-max/scripts/search.py "beauty spa wellness" --design-system -p "Serenity Spa"

# 为金融SaaS仪表板生成设计系统
python3 .opencode/skills/ui-ux-pro-max/scripts/search.py "fintech dashboard saas" --design-system -p "Finance App"
```

这会返回该产品类型推荐的：样式、配色、字体、布局模式等设计系统。


### 本项目示例

```

python3 .opencode/skills/ui-ux-pro-max/scripts/search.py "tv display large screen" --domain ux -n 5

```

得到结果

```

## UI Pro Max Search Results
**Domain:** ux | **Query:** tv display large screen
**Source:** ux-guidelines.csv | **Found:** 5 results

### Result 1
- **Category:** Responsive
- **Issue:** Breakpoint Testing
- **Platform:** Web
- **Description:** Test at all common screen sizes
- **Do:** Test at 320 375 414 768 1024 1440
- **Don't:** Only test on your device
- **Code Example Good:** Multiple device testing
- **Code Example Bad:** Single device development
- **Severity:** Medium

### Result 2
- **Category:** Performance
- **Issue:** Bundle Size
- **Platform:** Web
- **Description:** Large JavaScript slows interaction
- **Do:** Monitor and minimize bundle size
- **Don't:** Ignore bundle size growth
- **Code Example Good:** Bundle analyzer
- **Code Example Bad:** No size monitoring
- **Severity:** Medium

### Result 3
- **Category:** Accessibility
- **Issue:** Heading Hierarchy
- **Platform:** Web
- **Description:** Large bundles slow initial load
- **Do:** Split code by route/feature
- **Don't:** Single large bundle
- **Code Example Good:** dynamic import()
- **Code Example Bad:** All code in main bundle
- **Severity:** Medium

```