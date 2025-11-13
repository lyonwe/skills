# 商业化 toC 产品 Agent 与 Skill 系统设计方案（实现示例）

> 完整的端到端实现示例和部署指南

---

## 6. 完整实现示例

### 6.1 端到端示例：电商价格监控

这是一个完整的示例，展示如何使用 Agent + Skill 系统实现电商价格采集和监控。

**用户请求**:
```
"帮我采集京东和淘宝上 iPhone 15 Pro 的价格，更新到我的价格监控表格"
```

#### 步骤 1: Master Agent 接收请求并理解意图

```python
# master_agent_handler.py

class MasterAgentHandler:
    def __init__(self):
        self.model_router = ModelRouter()
        self.cost_optimizer = CostOptimizer(monthly_budget=1000.0)

    async def handle_user_request(self, user_input: str) -> Dict:
        """处理用户请求的主入口"""

        # 选择模型（Master Agent 需要强协调能力）
        model = self.model_router.select_model(
            task_type='planning',
            context_size=5000,
            priority='quality'
        )

        # 理解用户意图
        intent_prompt = f"""
        用户请求: {user_input}

        请分析这个请求并提取以下信息：
        1. 任务类型（data_collection, automation, analysis）
        2. 目标网站列表
        3. 要采集的数据字段
        4. 输出目标（表格名称、文件等）
        5. 是否需要定期执行

        以 JSON 格式返回。
        """

        caller = ResilientModelCaller(self.model_router)
        response = caller.call_with_fallback(
            primary_model=model,
            fallback_models=['gpt-5', 'kimi-k2'],
            prompt=intent_prompt
        )

        intent = json.loads(response['response'])

        print(f"📝 理解的意图: {json.dumps(intent, ensure_ascii=False, indent=2)}")

        # 澄清问题（如果需要）
        clarifications = await self.ask_clarifying_questions(intent)

        if clarifications:
            # 等待用户回答
            user_answers = await self.wait_for_user_answers(clarifications)
            intent.update(user_answers)

        # 启动 Planning Agent 生成执行计划
        execution_plan = await self.generate_execution_plan(intent)

        # 执行计划
        results = await self.execute_plan(execution_plan)

        # 返回结果
        return {
            'intent': intent,
            'plan': execution_plan,
            'results': results
        }

    async def ask_clarifying_questions(self, intent: Dict) -> List[Dict]:
        """生成澄清问题"""

        questions = []

        # 检查是否需要澄清产品型号
        if 'iPhone' in intent['query'] and not intent.get('product_models'):
            questions.append({
                'field': 'product_models',
                'question': '需要采集哪些 iPhone 型号？（iPhone 15 Pro, iPhone 15 Pro Max, 或全部）',
                'type': 'multiple_choice',
                'options': ['iPhone 15 Pro (256GB)', 'iPhone 15 Pro (512GB)', 'iPhone 15 Pro (1TB)', '全部']
            })

        # 检查是否需要澄清店铺类型
        if not intent.get('seller_type'):
            questions.append({
                'field': 'seller_type',
                'question': '只采集官方店还是所有店铺？',
                'type': 'single_choice',
                'options': ['只要官方店', '所有店铺']
            })

        # 检查输出表格
        if not intent.get('output_table'):
            questions.append({
                'field': 'output_table',
                'question': '数据存到哪个表格？',
                'type': 'text'
            })

        return questions

    async def wait_for_user_answers(self, questions: List[Dict]) -> Dict:
        """等待用户回答（在实际产品中这会是 WebSocket 或轮询）"""

        print("\n需要您确认几个细节：")
        answers = {}

        for q in questions:
            print(f"\n{q['question']}")

            if q['type'] == 'multiple_choice':
                for i, option in enumerate(q['options']):
                    print(f"  {i+1}. {option}")
                choice = input("请输入选项编号（多选用逗号分隔）: ")
                selected = [q['options'][int(i)-1] for i in choice.split(',')]
                answers[q['field']] = selected

            elif q['type'] == 'single_choice':
                for i, option in enumerate(q['options']):
                    print(f"  {i+1}. {option}")
                choice = input("请输入选项编号: ")
                answers[q['field']] = q['options'][int(choice)-1]

            elif q['type'] == 'text':
                answers[q['field']] = input("请输入: ")

        return answers

    async def generate_execution_plan(self, intent: Dict) -> Dict:
        """调用 Planning Agent 生成执行计划"""

        model = self.cost_optimizer.select_cost_aware_model(
            task_type='planning',
            context_size=10000,
            urgency='normal'
        )

        planning_prompt = f"""
        任务意图:
        {json.dumps(intent, ensure_ascii=False, indent=2)}

        请生成详细的执行计划，包括：
        1. 分阶段的步骤（每个步骤指定使用的 Skill）
        2. 每个步骤的具体参数
        3. 错误处理策略
        4. 预计执行时间

        返回 JSON 格式的执行计划。
        """

        caller = ResilientModelCaller(self.model_router)
        response = caller.call_with_fallback(
            primary_model=model,
            fallback_models=['gpt-5'],
            prompt=planning_prompt
        )

        plan = json.loads(response['response'])

        print(f"\n📋 执行计划:")
        print(json.dumps(plan, ensure_ascii=False, indent=2))

        return plan

    async def execute_plan(self, plan: Dict) -> Dict:
        """执行计划"""

        results = {
            'phases': [],
            'overall_status': 'pending'
        }

        # 创建 TodoList
        await self.create_todo_list(plan)

        for phase in plan['phases']:
            print(f"\n🚀 开始阶段 {phase['phase_number']}: {phase['name']}")

            # 更新 Todo 为 in_progress
            await self.update_todo(phase['phase_number'], 'in_progress')

            # 执行阶段
            phase_result = await self.execute_phase(phase)

            results['phases'].append(phase_result)

            if phase_result['status'] == 'failed':
                print(f"❌ 阶段 {phase['phase_number']} 失败: {phase_result['error']}")

                # 尝试 fallback 策略
                if 'fallback_plan' in phase:
                    print(f"🔄 尝试备用方案...")
                    phase_result = await self.execute_phase(phase['fallback_plan'])
                    results['phases'][-1] = phase_result

                if phase_result['status'] == 'failed':
                    results['overall_status'] = 'failed'
                    break

            # 更新 Todo 为 completed
            await self.update_todo(phase['phase_number'], 'completed')

            print(f"✅ 阶段 {phase['phase_number']} 完成")

        if results['overall_status'] != 'failed':
            results['overall_status'] = 'success'

        # 生成总结报告
        summary = await self.generate_summary(results)
        results['summary'] = summary

        return results

    async def execute_phase(self, phase: Dict) -> Dict:
        """执行单个阶段"""

        skill_name = phase['skill']
        skill_params = phase['parameters']

        # 根据 skill 选择合适的模型
        if skill_name == 'dynamic-scraper':
            # 数据采集可以用成本优化模型
            model = self.cost_optimizer.select_cost_aware_model(
                task_type='execution',
                context_size=5000,
                urgency='normal'
            )
        else:
            model = self.model_router.select_model(
                task_type='execution',
                context_size=5000,
                priority='balanced'
            )

        # 调用 Skill
        try:
            if skill_name == 'dynamic-scraper':
                result = await execute_dynamic_scraper(skill_params, model)
            elif skill_name == 'data-validator':
                result = await execute_data_validator(skill_params, model)
            elif skill_name == 'data-transformer':
                result = await execute_data_transformer(skill_params, model)
            elif skill_name == 'table-writer':
                result = await execute_table_writer(skill_params, model)
            else:
                raise ValueError(f"Unknown skill: {skill_name}")

            return {
                'status': 'success',
                'phase_name': phase['name'],
                'result': result
            }

        except Exception as e:
            return {
                'status': 'failed',
                'phase_name': phase['name'],
                'error': str(e)
            }

    async def create_todo_list(self, plan: Dict):
        """创建 Todo 列表"""
        # 在实际产品中，这会更新数据库或发送到前端
        print("\n📝 Todo 列表:")
        for phase in plan['phases']:
            print(f"  [ ] 阶段 {phase['phase_number']}: {phase['name']}")

    async def update_todo(self, phase_num: int, status: str):
        """更新 Todo 状态"""
        icon = "⏳" if status == "in_progress" else "✅"
        print(f"{icon} 阶段 {phase_num} - {status}")

    async def generate_summary(self, results: Dict) -> Dict:
        """生成执行总结"""

        model = 'kimi-k2'  # 生成总结用快速模型

        summary_prompt = f"""
        执行结果:
        {json.dumps(results, ensure_ascii=False, indent=2)}

        请生成用户友好的总结报告，包括：
        1. 采集了多少数据
        2. 数据质量如何
        3. 是否遇到问题及如何解决
        4. 数据已保存到哪里
        5. 建议的后续操作

        用简洁、友好的语言返回。
        """

        caller = ResilientModelCaller(self.model_router)
        response = caller.call_with_fallback(
            primary_model=model,
            fallback_models=['gpt-5'],
            prompt=summary_prompt
        )

        return response['response']

# 主执行函数
async def main():
    handler = MasterAgentHandler()

    user_request = "帮我采集京东和淘宝上 iPhone 15 Pro 的价格，更新到我的价格监控表格"

    result = await handler.handle_user_request(user_request)

    print("\n" + "="*80)
    print("📊 最终总结:")
    print(result['summary'])
    print("="*80)

if __name__ == "__main__":
    asyncio.run(main())
```

#### 步骤 2: Skill 执行实现

```python
# skill_executors.py

async def execute_dynamic_scraper(params: Dict, model: str) -> Dict:
    """执行 dynamic-scraper skill"""

    url = params['url']
    selectors = params['selectors']

    print(f"🔍 正在采集: {url}")

    # 使用 Playwright 进行采集
    from playwright.async_api import async_playwright

    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=True)
        page = await browser.new_page()

        try:
            # 导航到页面
            await page.goto(url)
            await page.wait_for_load_state('networkidle')

            # 等待内容加载
            await page.wait_for_selector(selectors['container'], timeout=10000)

            # 提取数据
            containers = await page.locator(selectors['container']).all()

            results = []
            for container in containers:
                item = {}

                for field, selector in selectors['fields'].items():
                    try:
                        element = container.locator(selector).first
                        if await element.count() > 0:
                            item[field] = await element.text_content()
                    except:
                        item[field] = None

                results.append(item)

            print(f"✅ 采集到 {len(results)} 个商品")

            return {
                'success': True,
                'data': results,
                'count': len(results)
            }

        except Exception as e:
            print(f"❌ 采集失败: {e}")
            return {
                'success': False,
                'error': str(e)
            }

        finally:
            await browser.close()


async def execute_data_validator(params: Dict, model: str) -> Dict:
    """执行 data-validator skill"""

    data = params['data']
    required_fields = params['required_fields']

    print(f"🔍 验证 {len(data)} 条数据...")

    # Schema 验证
    valid_items = []
    invalid_items = []

    for item in data:
        # 检查必需字段
        missing_fields = [f for f in required_fields if f not in item or not item[f]]

        if missing_fields:
            invalid_items.append({
                'item': item,
                'missing_fields': missing_fields
            })
        else:
            valid_items.append(item)

    # 异常检测（价格）
    if 'price' in required_fields:
        prices = [float(item['price']) for item in valid_items if item.get('price')]
        mean_price = sum(prices) / len(prices)
        std_price = (sum((p - mean_price)**2 for p in prices) / len(prices)) ** 0.5

        anomalies = []
        for item in valid_items:
            price = float(item.get('price', 0))
            z_score = abs((price - mean_price) / std_price) if std_price > 0 else 0

            if z_score > 3:  # 超过 3 个标准差
                anomalies.append({
                    'item': item,
                    'price': price,
                    'reason': 'suspiciously_high' if price > mean_price else 'suspiciously_low'
                })

    quality_score = len(valid_items) / len(data) if data else 0

    print(f"✅ 验证完成: {len(valid_items)}/{len(data)} 有效 (质量分数: {quality_score:.2%})")

    return {
        'success': True,
        'valid_count': len(valid_items),
        'invalid_count': len(invalid_items),
        'quality_score': quality_score,
        'valid_data': valid_items,
        'issues': {
            'missing_fields': invalid_items,
            'anomalies': anomalies if 'anomalies' in locals() else []
        }
    }


async def execute_data_transformer(params: Dict, model: str) -> Dict:
    """执行 data-transformer skill"""

    data = params['data']

    print(f"🔄 转换 {len(data)} 条数据...")

    transformed_data = []

    for item in data:
        transformed_item = item.copy()

        # 清洗文本
        if 'title' in transformed_item:
            transformed_item['title'] = transformed_item['title'].strip()

        # 规范化价格
        if 'price' in transformed_item:
            price_str = transformed_item['price']
            # 移除货币符号和逗号
            price_clean = price_str.replace('¥', '').replace(',', '').strip()
            transformed_item['price'] = float(price_clean)

        # 添加时间戳
        transformed_item['scraped_at'] = datetime.now().isoformat()

        # 添加来源平台
        if 'url' in transformed_item:
            if 'jd.com' in transformed_item['url']:
                transformed_item['platform'] = '京东'
            elif 'taobao.com' in transformed_item['url']:
                transformed_item['platform'] = '淘宝'

        transformed_data.append(transformed_item)

    print(f"✅ 转换完成")

    return {
        'success': True,
        'data': transformed_data
    }


async def execute_table_writer(params: Dict, model: str) -> Dict:
    """执行 table-writer skill"""

    table_name = params['table_name']
    data = params['data']
    mode = params.get('mode', 'append')

    print(f"📝 写入 {len(data)} 条数据到表格 '{table_name}' (模式: {mode})...")

    try:
        # 假设这里连接到实际数据库
        # 这里用 SQLite 做示例
        import sqlite3

        conn = sqlite3.connect(f'{table_name}.db')
        cursor = conn.cursor()

        # 创建表（如果不存在）
        if data:
            columns = list(data[0].keys())
            create_sql = f"""
            CREATE TABLE IF NOT EXISTS {table_name} (
                {', '.join([f'{col} TEXT' for col in columns])}
            )
            """
            cursor.execute(create_sql)

        # 插入数据
        if mode == 'replace':
            cursor.execute(f"DELETE FROM {table_name}")

        for item in data:
            placeholders = ', '.join(['?'] * len(item))
            columns = ', '.join(item.keys())
            sql = f"INSERT INTO {table_name} ({columns}) VALUES ({placeholders})"
            cursor.execute(sql, list(item.values()))

        conn.commit()
        conn.close()

        print(f"✅ 数据已写入表格 '{table_name}'")

        return {
            'success': True,
            'rows_written': len(data),
            'table': table_name
        }

    except Exception as e:
        print(f"❌ 写入失败: {e}")
        return {
            'success': False,
            'error': str(e)
        }
```

#### 步骤 3: 完整执行流程

```python
# 执行示例的完整流程

"""
用户输入:
"帮我采集京东和淘宝上 iPhone 15 Pro 的价格，更新到我的价格监控表格"

执行流程:

1. Master Agent 理解意图
   模型: claude-sonnet-4.5 (需要强理解能力)
   输出: {
     "task_type": "data_collection",
     "targets": ["京东", "淘宝"],
     "query": "iPhone 15 Pro",
     "data_fields": ["title", "price", "seller", "url"],
     "output_table": "price_monitoring"
   }

2. 澄清问题
   用户交互:
   Q: "需要采集哪些 iPhone 型号？"
   A: "全部"
   Q: "只采集官方店还是所有店铺？"
   A: "所有店铺"
   Q: "数据存到哪个表格？"
   A: "价格监控"

3. Planning Agent 生成执行计划
   模型: claude-sonnet-4.5 (需要强规划能力)
   输出: {
     "phases": [
       {
         "phase_number": 1,
         "name": "京东数据采集",
         "skill": "dynamic-scraper",
         "parameters": {
           "url": "https://search.jd.com/Search?keyword=iPhone%2015%20Pro",
           "selectors": {
             "container": ".gl-i-wrap",
             "fields": {
               "title": ".p-name a",
               "price": ".p-price strong",
               "seller": ".p-shopnum"
             }
           }
         }
       },
       {
         "phase_number": 2,
         "name": "淘宝数据采集",
         "skill": "dynamic-scraper",
         "parameters": { ... }
       },
       {
         "phase_number": 3,
         "name": "数据验证",
         "skill": "data-validator",
         "parameters": {
           "required_fields": ["title", "price"]
         }
       },
       {
         "phase_number": 4,
         "name": "数据转换",
         "skill": "data-transformer",
         "parameters": {}
       },
       {
         "phase_number": 5,
         "name": "写入表格",
         "skill": "table-writer",
         "parameters": {
           "table_name": "price_monitoring",
           "mode": "append"
         }
       }
     ]
   }

4. Execution Agent 执行各阶段
   阶段 1 & 2 并行执行 (采集京东和淘宝)
   模型: deepseek-v3.1 (性价比高，适合数据采集)

   阶段 3 验证数据
   模型: deepseek-v3.1 (简单验证任务)

   阶段 4 转换数据
   模型: deepseek-v3.1

   阶段 5 写入表格
   模型: deepseek-v3.1

5. Review Agent 质量审查
   模型: claude-sonnet-4.5 (需要审查能力)
   检查:
   - 数据完整性: 95%
   - 价格异常: 发现 2 个异常低价
   - 重复项: 3 个

6. Master Agent 生成总结
   模型: kimi-k2 (快速生成总结)

   输出:
   """
   ✅ 任务完成！

   采集结果:
   - 京东: 30 个商品
   - 淘宝: 28 个商品
   - 总计: 58 个商品

   数据质量:
   - 有效数据: 55/58 (95%)
   - 发现 2 个异常低价（已标记）
   - 发现 3 个重复项（已去除）

   价格范围:
   - 最低价: ¥6,999
   - 最高价: ¥9,999
   - 平均价: ¥7,856

   数据已保存到"价格监控"表格

   建议的后续操作:
   1. 查看标记的异常低价商品
   2. 设置价格变化提醒
   3. 启用每日自动更新
   """

总成本估算:
- Master Agent (claude-sonnet-4.5): ~1,000 tokens × $0.015/1k = $0.015
- Planning Agent (claude-sonnet-4.5): ~3,000 tokens × $0.015/1k = $0.045
- Execution Agents (deepseek-v3.1): ~15,000 tokens × $0.001/1k = $0.015
- Review Agent (claude-sonnet-4.5): ~2,000 tokens × $0.015/1k = $0.030
- Summary (kimi-k2): ~500 tokens × $0.012/1k = $0.006

总计: ~$0.111 (约 ¥0.80)

执行时间:
- Phase 1 & 2 并行: 60秒
- Phase 3-5 顺序: 15秒
- 总计: ~75秒
"""
```

---

## 7. 部署与运维

### 7.1 系统架构部署

```yaml
# docker-compose.yml

version: '3.8'

services:
  # Master Agent 服务
  master-agent:
    build: ./master-agent
    environment:
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - DEEPSEEK_API_KEY=${DEEPSEEK_API_KEY}
      - MOONSHOT_API_KEY=${MOONSHOT_API_KEY}
      - REDIS_URL=redis://redis:6379
      - DB_URL=postgresql://user:pass@db:5432/agents
    depends_on:
      - redis
      - db
      - browser-pool
    ports:
      - "8000:8000"
    restart: unless-stopped

  # Planning Agent 服务
  planning-agent:
    build: ./planning-agent
    environment:
      - API_KEYS=${API_KEYS}
      - REDIS_URL=redis://redis:6379
    depends_on:
      - redis
    restart: unless-stopped

  # Execution Agent 服务 (可横向扩展)
  execution-agent:
    build: ./execution-agent
    environment:
      - API_KEYS=${API_KEYS}
      - BROWSER_POOL_URL=http://browser-pool:9222
      - REDIS_URL=redis://redis:6379
    depends_on:
      - redis
      - browser-pool
    deploy:
      replicas: 3  # 3 个执行实例
    restart: unless-stopped

  # 浏览器池服务
  browser-pool:
    image: browserless/chrome:latest
    environment:
      - MAX_CONCURRENT_SESSIONS=10
      - CONNECTION_TIMEOUT=60000
    ports:
      - "9222:3000"
    restart: unless-stopped

  # Redis (任务队列 & 缓存)
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    restart: unless-stopped

  # PostgreSQL (数据持久化)
  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_USER=agent_user
      - POSTGRES_PASSWORD=agent_pass
      - POSTGRES_DB=agents
    volumes:
      - postgres-data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    restart: unless-stopped

  # 监控服务 (Prometheus + Grafana)
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    ports:
      - "9090:9090"
    restart: unless-stopped

  grafana:
    image: grafana/grafana:latest
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana-data:/var/lib/grafana
      - ./monitoring/grafana-dashboards:/etc/grafana/provisioning/dashboards
    ports:
      - "3000:3000"
    depends_on:
      - prometheus
    restart: unless-stopped

volumes:
  redis-data:
  postgres-data:
  prometheus-data:
  grafana-data:
```

### 7.2 Kubernetes 部署配置

```yaml
# kubernetes/deployment.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: master-agent
spec:
  replicas: 2
  selector:
    matchLabels:
      app: master-agent
  template:
    metadata:
      labels:
        app: master-agent
    spec:
      containers:
      - name: master-agent
        image: your-registry/master-agent:latest
        ports:
        - containerPort: 8000
        env:
        - name: ANTHROPIC_API_KEY
          valueFrom:
            secretKeyRef:
              name: api-keys
              key: anthropic
        - name: OPENAI_API_KEY
          valueFrom:
            secretKeyRef:
              name: api-keys
              key: openai
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8000
          initialDelaySeconds: 5
          periodSeconds: 5

---

apiVersion: apps/v1
kind: Deployment
metadata:
  name: execution-agent
spec:
  replicas: 5  # 可根据负载自动扩展
  selector:
    matchLabels:
      app: execution-agent
  template:
    metadata:
      labels:
        app: execution-agent
    spec:
      containers:
      - name: execution-agent
        image: your-registry/execution-agent:latest
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"

---

apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: execution-agent-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: execution-agent
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### 7.3 监控与告警

```python
# monitoring/metrics.py

from prometheus_client import Counter, Histogram, Gauge
import time

# 指标定义
agent_requests_total = Counter(
    'agent_requests_total',
    'Total number of agent requests',
    ['agent_type', 'status']
)

agent_duration_seconds = Histogram(
    'agent_duration_seconds',
    'Time spent processing agent requests',
    ['agent_type']
)

model_api_calls_total = Counter(
    'model_api_calls_total',
    'Total number of model API calls',
    ['model_name', 'status']
)

model_api_cost_total = Counter(
    'model_api_cost_total',
    'Total cost of model API calls in USD',
    ['model_name']
)

active_tasks = Gauge(
    'active_tasks',
    'Number of currently active tasks'
)

browser_instances = Gauge(
    'browser_instances',
    'Number of active browser instances'
)

data_quality_score = Gauge(
    'data_quality_score',
    'Data quality score (0-1)',
    ['task_id']
)

# 使用示例
def monitor_agent_execution(agent_type: str):
    """监控 agent 执行的装饰器"""

    def decorator(func):
        async def wrapper(*args, **kwargs):
            active_tasks.inc()
            start_time = time.time()

            try:
                result = await func(*args, **kwargs)

                # 记录成功
                agent_requests_total.labels(agent_type=agent_type, status='success').inc()

                return result

            except Exception as e:
                # 记录失败
                agent_requests_total.labels(agent_type=agent_type, status='error').inc()
                raise

            finally:
                # 记录执行时间
                duration = time.time() - start_time
                agent_duration_seconds.labels(agent_type=agent_type).observe(duration)
                active_tasks.dec()

        return wrapper
    return decorator

def monitor_model_call(model_name: str, cost: float):
    """监控模型调用"""
    model_api_calls_total.labels(model_name=model_name, status='success').inc()
    model_api_cost_total.labels(model_name=model_name).inc(cost)
```

```yaml
# monitoring/alert-rules.yml

groups:
  - name: agent_alerts
    interval: 30s
    rules:
      # API 成本告警
      - alert: HighAPICost
        expr: increase(model_api_cost_total[1h]) > 10
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "API cost is high"
          description: "API cost exceeded $10 in the last hour"

      # 任务失败率告警
      - alert: HighFailureRate
        expr: |
          rate(agent_requests_total{status="error"}[5m]) /
          rate(agent_requests_total[5m]) > 0.1
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High agent failure rate"
          description: "Agent failure rate is above 10%"

      # 数据质量告警
      - alert: LowDataQuality
        expr: data_quality_score < 0.8
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "Low data quality detected"
          description: "Data quality score is below 0.8"

      # 浏览器实例过多
      - alert: TooManyBrowsers
        expr: browser_instances > 50
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Too many browser instances"
          description: "Browser instance count is above 50"
```

---

## 8. 最佳实践与优化

### 8.1 性能优化清单

**1. 并行执行优化**
```python
# ✅ 好: 并行执行独立任务
async def scrape_multiple_sites():
    tasks = [
        scrape_jd(),
        scrape_taobao(),
        scrape_pdd()
    ]
    results = await asyncio.gather(*tasks)

# ❌ 差: 顺序执行
async def scrape_multiple_sites():
    jd = await scrape_jd()
    tb = await scrape_taobao()
    pdd = await scrape_pdd()
```

**2. 浏览器实例复用**
```python
# ✅ 好: 复用浏览器上下文
async with async_playwright() as p:
    browser = await p.chromium.launch()
    context = await browser.new_context()

    for url in urls:
        page = await context.new_page()
        await scrape_page(page, url)
        await page.close()

    await browser.close()

# ❌ 差: 每个页面都启动新浏览器
for url in urls:
    async with async_playwright() as p:
        browser = await p.chromium.launch()  # 太慢！
        page = await browser.new_page()
        await scrape_page(page, url)
        await browser.close()
```

**3. 智能等待策略**
```python
# ✅ 好: 等待具体条件
await page.wait_for_selector('.results', state='visible')

# ❌ 差: 固定延迟
await asyncio.sleep(5)  # 可能太长或太短
```

**4. 资源过滤**
```python
# ✅ 好: 阻止不必要的资源加载
await page.route('**/*.{png,jpg,gif,css}', lambda route: route.abort())

# 提速 50-70%！
```

### 8.2 成本优化策略

**模型选择矩阵**:

| 任务类型 | 推荐模型 | 原因 | 成本/1k tokens |
|---------|---------|------|----------------|
| 意图理解 | Claude Sonnet 4.5 | 强理解能力 | $0.015 |
| 任务规划 | Claude Sonnet 4.5 | 强推理能力 | $0.015 |
| 代码执行 | DeepSeek v3.1 | 代码能力强 + 便宜 | $0.001 |
| 数据处理 | DeepSeek v3.1 | 性价比最高 | $0.001 |
| 质量审查 | Claude Sonnet 4.5 | 审查能力强 | $0.015 |
| 快速响应 | Kimi K2 | 速度快 + 中文好 | $0.012 |
| 创意生成 | GPT-5 | 创意能力强 | $0.030 |

**成本节省建议**:
1. 数据采集、验证、转换等重复性任务使用 **DeepSeek v3.1**（节省 90% 成本）
2. 关键决策（规划、审查）使用 **Claude Sonnet 4.5**（保证质量）
3. 并行任务使用 **混合模型**（主任务用 Claude，辅助任务用 DeepSeek）
4. 启用**结果缓存**（相同请求复用结果）

### 8.3 可靠性最佳实践

**1. 断点续传**
```python
class ResumableTask:
    """支持断点续传的任务"""

    def __init__(self, task_id: str):
        self.task_id = task_id
        self.checkpoint_file = f"checkpoints/{task_id}.json"

    async def execute_with_resume(self, phases: List[Dict]):
        # 加载检查点
        completed_phases = self.load_checkpoint()

        for i, phase in enumerate(phases):
            if i in completed_phases:
                print(f"⏭️  Skipping completed phase {i}")
                continue

            # 执行阶段
            result = await self.execute_phase(phase)

            # 保存检查点
            completed_phases.add(i)
            self.save_checkpoint(completed_phases)

    def save_checkpoint(self, completed_phases: Set[int]):
        with open(self.checkpoint_file, 'w') as f:
            json.dump({'completed': list(completed_phases)}, f)

    def load_checkpoint(self) -> Set[int]:
        if os.path.exists(self.checkpoint_file):
            with open(self.checkpoint_file) as f:
                data = json.load(f)
                return set(data['completed'])
        return set()
```

**2. 幂等性保证**
```python
def idempotent_write(table: str, data: List[Dict], unique_key: str):
    """幂等的数据写入（避免重复）"""

    for item in data:
        # 检查是否已存在
        existing = db.query(f"SELECT * FROM {table} WHERE {unique_key} = ?", item[unique_key])

        if existing:
            # 更新
            db.update(table, item, where={unique_key: item[unique_key]})
        else:
            # 插入
            db.insert(table, item)
```

**3. 降级策略**
```python
class GracefulDegradation:
    """优雅降级策略"""

    async def scrape_with_degradation(self, url: str):
        try:
            # 尝试完整采集（包括图片、评论等）
            return await self.full_scrape(url)

        except TooSlowError:
            # 降级: 只采集基本信息
            return await self.basic_scrape(url)

        except BotDetectionError:
            # 降级: 使用 API（如果有）
            if self.has_api():
                return await self.api_scrape(url)
            else:
                # 最终降级: 手动标记
                return await self.manual_flag(url)
```

### 8.4 安全性最佳实践

**1. API 密钥管理**
```python
# ✅ 好: 使用环境变量或密钥管理服务
import os
from azure.keyvault.secrets import SecretClient

api_key = os.environ.get('ANTHROPIC_API_KEY')  # 环境变量
# 或
secret_client = SecretClient(vault_url="...", credential=credential)
api_key = secret_client.get_secret("anthropic-api-key").value

# ❌ 差: 硬编码
api_key = "sk-ant-xxx"  # 永远不要这样做！
```

**2. 输入验证**
```python
def validate_user_input(user_input: str) -> bool:
    """验证用户输入，防止注入攻击"""

    # 检查长度
    if len(user_input) > 1000:
        raise ValueError("Input too long")

    # 检查危险字符
    dangerous_patterns = [
        r'<script',
        r'javascript:',
        r'onerror=',
        r'DROP TABLE',
        r'DELETE FROM'
    ]

    for pattern in dangerous_patterns:
        if re.search(pattern, user_input, re.IGNORECASE):
            raise ValueError("Dangerous input detected")

    return True
```

**3. 速率限制**
```python
from ratelimit import limits, sleep_and_retry

# 限制每分钟 10 次调用
@sleep_and_retry
@limits(calls=10, period=60)
def call_external_api(url: str):
    return requests.get(url)
```

---

## 9. 总结

### 9.1 核心设计原则回顾

1. **渐进式披露** - Level 1 (元数据) → Level 2 (Skill 主体) → Level 3 (资源)
2. **Agent 分层** - Master → Planning → Execution → Review
3. **智能模型选择** - 根据任务、预算、紧急程度选择最佳模型
4. **并行执行** - 独立任务并行，依赖任务顺序
5. **优雅降级** - 主策略 → 备用策略 → 手动标记

### 9.2 技术栈建议

**后端**:
- Python 3.10+ (异步支持)
- FastAPI (API 服务)
- Celery + Redis (任务队列)
- PostgreSQL (数据持久化)
- Playwright (浏览器自动化)

**模型 API**:
- Anthropic Claude Sonnet 4.5 (规划、审查)
- OpenAI GPT-5 (通用任务)
- DeepSeek v3.1 (成本优化)
- Moonshot Kimi K2 (快速响应)

**基础设施**:
- Docker + Kubernetes (容器化)
- Prometheus + Grafana (监控)
- Redis (缓存 + 队列)
- S3/OSS (文件存储)

### 9.3 关键指标

**性能**:
- 平均响应时间: < 2 分钟
- 并发处理能力: 100+ 任务/分钟
- 数据采集成功率: > 95%

**成本**:
- 单次任务成本: $0.05 - $0.50
- 月度预算: $500 - $5000 (根据规模)

**质量**:
- 数据质量分数: > 0.9
- 任务成功率: > 95%
- 用户满意度: > 4.5/5.0

---

## 附录

### A. 常见问题解答

**Q1: 如何选择合适的模型？**
A: 使用 ModelRouter 根据任务类型、上下文大小、优先级自动选择。规划用 Claude，执行用 DeepSeek。

**Q2: 如何应对反爬虫？**
A: 使用 anti-bot-handler skill，包括 User-Agent 轮换、代理池、速率限制、验证码识别。

**Q3: 数据采集失败怎么办？**
A: 实现 3 层容错：重试（3次）→ 备用策略 → 手动标记。

**Q4: 如何控制成本？**
A: 使用 CostOptimizer，重复任务用 DeepSeek（$0.001/1k），关键决策用 Claude（$0.015/1k）。

**Q5: 系统如何扩展？**
A: Execution Agents 无状态，可水平扩展。使用 Kubernetes HPA 自动伸缩。

### B. 参考资源

- Anthropic Skills Repo: https://github.com/anthropics/skills
- Claude Code Repo: https://github.com/anthropics/claude-code
- Playwright Docs: https://playwright.dev/python/
- Agent SDK: https://docs.anthropic.com/en/api/agent-sdk/overview

---

**文档完成！**

这份全面的设计方案涵盖了：
✅ 架构设计（Agent 分层、Skill 系统）
✅ 多模型 API 调用策略（Claude/GPT-5/DeepSeek/Kimi）
✅ 完整实现示例（端到端价格监控）
✅ 部署与运维（Docker/K8s/监控）
✅ 最佳实践（性能、成本、可靠性、安全性）

可直接用于商业化 toC 产品开发！
