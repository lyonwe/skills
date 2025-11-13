# 商业化 toC 产品 Agent 与 Skill 系统设计方案（续篇）

> 接续主文档，包含剩余 Skills 设计、实现指南、多模型 API 策略

---

## 4.4 Dynamic Scraper Skill（继续）

### 4.4 Dynamic Scraper Skill

**目标**: 采集 JavaScript 渲染的动态网页

```markdown
---
name: dynamic-scraper
description: Extract data from JavaScript-heavy websites, Single Page Applications (SPAs), and dynamically loaded content using browser automation. Use when web-scraper fails due to JS rendering, lazy loading, or infinite scroll.
license: Apache 2.0
allowed-tools: [Bash, Read, Write, TodoWrite]
---

# Dynamic Scraper Skill

## Overview

To extract data from modern JavaScript-heavy websites, use this skill. Built on Playwright for full browser automation, handling SPAs, AJAX content, and dynamic page updates.

**When to use**:
- Single Page Applications (React, Vue, Angular)
- Content loaded via AJAX/Fetch
- Infinite scroll pages
- Lazy-loaded images/content
- Sites requiring user interaction before data appears

**vs. web-scraper skill**:
- web-scraper: Faster, for static HTML
- dynamic-scraper: Slower but handles JS rendering

## Quick Start

### Basic Dynamic Scraping

```python
from playwright.sync_api import sync_playwright

def scrape_dynamic_page(url, item_selector):
    """Scrape JavaScript-rendered page"""
    with sync_playwright() as p:
        browser = p.chromium.launch(headless=True)
        page = browser.new_page()

        # Navigate and wait for JS to execute
        page.goto(url)
        page.wait_for_load_state('networkidle')  # Critical!

        # Wait for content to render
        page.wait_for_selector(item_selector, timeout=10000)

        # Extract data
        items = page.locator(item_selector).all()
        results = []

        for item in items:
            # Extract text, attributes, etc.
            data = {
                'text': item.text_content(),
                'html': item.inner_html()
            }
            results.append(data)

        browser.close()
        return results
```

## Dynamic Content Patterns

### Pattern 1: Waiting for AJAX Content

```python
def scrape_ajax_content(page, trigger_selector, content_selector):
    """Handle AJAX-loaded content"""

    # Trigger AJAX load (e.g., click "Load More")
    page.click(trigger_selector)

    # Wait for new content to appear
    page.wait_for_selector(content_selector, state='visible')

    # Wait for network activity to settle
    page.wait_for_load_state('networkidle')

    # Now safe to extract
    return page.locator(content_selector).all()
```

### Pattern 2: Infinite Scroll

```python
def scrape_infinite_scroll(page, item_selector, max_scrolls=20):
    """Handle infinite scroll pages"""
    all_items = set()
    no_new_items_count = 0

    for scroll in range(max_scrolls):
        # Get current items
        items = page.locator(item_selector).all()
        current_count = len(items)

        # Add to set (deduplication)
        for item in items:
            item_id = item.get_attribute('data-id') or item.text_content()
            all_items.add(item_id)

        # Scroll to bottom
        page.evaluate('window.scrollTo(0, document.body.scrollHeight)')

        # Wait for potential new items
        page.wait_for_timeout(2000)

        # Check if new items loaded
        new_items = page.locator(item_selector).all()
        if len(new_items) == current_count:
            no_new_items_count += 1
            if no_new_items_count >= 3:
                break  # No new items after 3 attempts
        else:
            no_new_items_count = 0

    return list(all_items)
```

### Pattern 3: Pagination with JavaScript

```python
def scrape_js_pagination(page, item_selector, next_button_selector):
    """Handle JS-based pagination"""
    all_results = []
    page_num = 1

    while True:
        # Wait for current page content
        page.wait_for_selector(item_selector, timeout=10000)

        # Extract current page items
        items = extract_items(page, item_selector)
        all_results.extend(items)

        print(f"Page {page_num}: Extracted {len(items)} items")

        # Check for next page button
        next_button = page.locator(next_button_selector)
        if next_button.count() == 0:
            break

        if not next_button.is_enabled():
            break

        # Click next page
        next_button.click()

        # Wait for page transition
        page.wait_for_load_state('networkidle')

        page_num += 1

    return all_results
```

### Pattern 4: Lazy-Loaded Images

```python
def scrape_lazy_images(page, container_selector):
    """Force load lazy-loaded images"""

    # Scroll through entire page to trigger lazy loading
    page.evaluate("""
        () => {
            return new Promise((resolve) => {
                let totalHeight = 0;
                const distance = 100;
                const timer = setInterval(() => {
                    window.scrollBy(0, distance);
                    totalHeight += distance;

                    if(totalHeight >= document.body.scrollHeight) {
                        clearInterval(timer);
                        resolve();
                    }
                }, 100);
            });
        }
    """)

    # Wait for images to load
    page.wait_for_load_state('networkidle')

    # Now extract image URLs
    containers = page.locator(container_selector).all()
    images = []

    for container in containers:
        img = container.locator('img').first
        if img.count() > 0:
            src = img.get_attribute('src') or img.get_attribute('data-src')
            if src:
                images.append(src)

    return images
```

## Advanced Techniques

### Intercepting Network Requests

```python
def scrape_with_network_intercept(page, url):
    """Intercept and analyze network requests"""
    api_responses = []

    # Listen to network responses
    def handle_response(response):
        if '/api/' in response.url:
            try:
                data = response.json()
                api_responses.append(data)
            except:
                pass

    page.on('response', handle_response)

    # Navigate and trigger requests
    page.goto(url)
    page.wait_for_load_state('networkidle')

    # Return intercepted API data (often cleaner than scraping HTML)
    return api_responses
```

### Handling Shadow DOM

```python
def scrape_shadow_dom(page):
    """Extract content from Shadow DOM"""

    # JavaScript to pierce shadow DOM
    data = page.evaluate("""
        () => {
            const shadowHost = document.querySelector('#shadow-host');
            const shadowRoot = shadowHost.shadowRoot;
            const shadowContent = shadowRoot.querySelector('.content');
            return shadowContent.textContent;
        }
    """)

    return data
```

### Waiting for Specific Conditions

```python
def wait_for_condition(page, condition_js, timeout=30000):
    """Wait for custom JavaScript condition"""

    page.wait_for_function(condition_js, timeout=timeout)

# Example: Wait until price is loaded
wait_for_condition(page, "document.querySelector('.price').textContent !== '...'")

# Example: Wait until item count reaches minimum
wait_for_condition(page, "document.querySelectorAll('.item').length >= 10")
```

## Performance Optimization

### Block Unnecessary Resources

```python
def scrape_fast(page, url, item_selector):
    """Speed up scraping by blocking images, fonts, etc."""

    # Block resource types
    page.route('**/*', lambda route: (
        route.abort() if route.request.resource_type in ['image', 'font', 'media']
        else route.continue_()
    ))

    page.goto(url)
    page.wait_for_selector(item_selector)
    return extract_data(page, item_selector)
```

### Reuse Browser Context

```python
def scrape_multiple_pages(urls, item_selector):
    """Reuse browser for multiple pages (faster)"""
    with sync_playwright() as p:
        browser = p.chromium.launch(headless=True)
        context = browser.new_context()

        all_results = []

        for url in urls:
            page = context.new_page()
            page.goto(url)
            page.wait_for_selector(item_selector)

            results = extract_data(page, item_selector)
            all_results.extend(results)

            page.close()  # Close page, but reuse context

        browser.close()

    return all_results
```

## Error Handling

### Handle Timeouts Gracefully

```python
def scrape_with_timeout_recovery(page, url, selectors, timeout=10000):
    """Try multiple selectors if first times out"""

    page.goto(url)
    page.wait_for_load_state('networkidle')

    for selector in selectors:
        try:
            page.wait_for_selector(selector, timeout=timeout)
            return page.locator(selector).all()
        except TimeoutError:
            print(f"Selector '{selector}' timed out, trying next...")
            continue

    raise Exception("All selectors failed")
```

### Detect and Handle Page Changes

```python
def scrape_with_change_detection(page, url, selector, expected_count_min=1):
    """Detect if page structure has changed"""

    page.goto(url)
    page.wait_for_load_state('networkidle')

    items = page.locator(selector).all()

    if len(items) < expected_count_min:
        # Page structure may have changed
        # Take screenshot for debugging
        page.screenshot(path='page_structure_changed.png')

        # Try intelligent re-location
        alternative_selector = ai_find_similar_elements(page, selector)
        if alternative_selector:
            items = page.locator(alternative_selector).all()

    return items
```

## Scripts

### scripts/dynamic_batch_scraper.py

Parallel dynamic scraping with browser pool:

```python
#!/usr/bin/env python3
"""
Batch scrape dynamic pages with browser instance pooling

Usage:
    python scripts/dynamic_batch_scraper.py \
        --urls urls.txt \
        --selector ".product" \
        --pool-size 3 \
        --output results.json

Features:
- Browser instance pooling (reuse browsers)
- Parallel scraping with concurrency control
- Progress tracking
- Automatic retries
"""

# See script for full implementation
```

## Best Practices

1. **Always wait for networkidle**:
   ```python
   page.goto(url)
   page.wait_for_load_state('networkidle')  # Critical for SPAs
   ```

2. **Use explicit waits over fixed delays**:
   ```python
   # ❌ Bad
   time.sleep(5)

   # ✅ Good
   page.wait_for_selector('.results', state='visible')
   ```

3. **Handle popups and overlays**:
   ```python
   # Dismiss cookie consent
   try:
       page.click('button:has-text("Accept")', timeout=3000)
   except:
       pass  # No popup, continue

   # Close modal if present
   if page.locator('.modal.visible').count() > 0:
       page.click('.modal .close-button')
   ```

4. **Set reasonable timeouts**:
   ```python
   page.set_default_timeout(30000)  # 30 seconds max
   ```

5. **Clean up resources**:
   ```python
   try:
       # Scraping logic
       pass
   finally:
       page.close()
       browser.close()
   ```
```

### 4.5 Data Validator Skill

**目标**: 验证采集数据的完整性和正确性

```markdown
---
name: data-validator
description: Validate extracted data for completeness, correctness, and quality. Use after data collection to ensure data meets requirements before storage or delivery.
license: Apache 2.0
allowed-tools: [Read, Write]
---

# Data Validator Skill

## Overview

To ensure collected data meets quality standards, use this skill. Validates schema compliance, detects anomalies, and flags issues before data reaches users.

## Validation Checks

### 1. Schema Validation

```python
from typing import List, Dict, Optional
from pydantic import BaseModel, ValidationError, validator

class ProductSchema(BaseModel):
    """Define expected data structure"""
    title: str
    price: float
    url: str
    platform: str
    review_count: Optional[int] = None
    seller_name: Optional[str] = None

    @validator('price')
    def price_must_be_positive(cls, v):
        if v <= 0:
            raise ValueError('Price must be positive')
        return v

    @validator('url')
    def url_must_be_valid(cls, v):
        if not v.startswith('http'):
            raise ValueError('Invalid URL')
        return v

def validate_schema(data: List[Dict]) -> Dict:
    """Validate data against schema"""
    valid_items = []
    invalid_items = []

    for item in data:
        try:
            validated = ProductSchema(**item)
            valid_items.append(validated.dict())
        except ValidationError as e:
            invalid_items.append({
                'data': item,
                'errors': e.errors()
            })

    return {
        'valid': valid_items,
        'invalid': invalid_items,
        'valid_count': len(valid_items),
        'invalid_count': len(invalid_items),
        'success_rate': len(valid_items) / len(data) if data else 0
    }
```

### 2. Completeness Check

```python
def check_completeness(data: List[Dict], required_fields: List[str]) -> Dict:
    """Check for missing required fields"""
    incomplete_items = []

    for idx, item in enumerate(data):
        missing_fields = [
            field for field in required_fields
            if field not in item or item[field] is None or item[field] == ''
        ]

        if missing_fields:
            incomplete_items.append({
                'index': idx,
                'item': item,
                'missing_fields': missing_fields
            })

    completeness_rate = 1 - (len(incomplete_items) / len(data))

    return {
        'complete_count': len(data) - len(incomplete_items),
        'incomplete_count': len(incomplete_items),
        'completeness_rate': completeness_rate,
        'incomplete_items': incomplete_items
    }
```

### 3. Anomaly Detection

```python
import numpy as np
from scipy import stats

def detect_anomalies(data: List[Dict], field: str, method='zscore', threshold=3) -> Dict:
    """Detect statistical anomalies in numeric fields"""

    values = [item[field] for item in data if field in item and item[field] is not None]

    if not values:
        return {'anomalies': [], 'anomaly_count': 0}

    values_array = np.array(values)

    if method == 'zscore':
        # Z-score method
        z_scores = np.abs(stats.zscore(values_array))
        anomaly_indices = np.where(z_scores > threshold)[0]

    elif method == 'iqr':
        # Interquartile Range method
        q1 = np.percentile(values_array, 25)
        q3 = np.percentile(values_array, 75)
        iqr = q3 - q1
        lower_bound = q1 - (1.5 * iqr)
        upper_bound = q3 + (1.5 * iqr)
        anomaly_indices = np.where(
            (values_array < lower_bound) | (values_array > upper_bound)
        )[0]

    anomalies = [
        {
            'index': int(idx),
            'value': values[idx],
            'item': data[idx]
        }
        for idx in anomaly_indices
    ]

    return {
        'anomalies': anomalies,
        'anomaly_count': len(anomalies),
        'anomaly_rate': len(anomalies) / len(data),
        'field_stats': {
            'mean': float(np.mean(values_array)),
            'median': float(np.median(values_array)),
            'std': float(np.std(values_array)),
            'min': float(np.min(values_array)),
            'max': float(np.max(values_array))
        }
    }
```

### 4. Duplicate Detection

```python
def detect_duplicates(data: List[Dict], key_fields: List[str]) -> Dict:
    """Detect duplicate items based on key fields"""
    seen = {}
    duplicates = []

    for idx, item in enumerate(data):
        # Create composite key
        key = tuple(item.get(field) for field in key_fields)

        if key in seen:
            duplicates.append({
                'index': idx,
                'duplicate_of_index': seen[key],
                'item': item
            })
        else:
            seen[key] = idx

    return {
        'unique_count': len(seen),
        'duplicate_count': len(duplicates),
        'duplicates': duplicates
    }
```

### 5. Data Type Validation

```python
def validate_data_types(data: List[Dict], type_spec: Dict[str, type]) -> Dict:
    """Validate field data types"""
    type_errors = []

    for idx, item in enumerate(data):
        for field, expected_type in type_spec.items():
            if field in item and item[field] is not None:
                if not isinstance(item[field], expected_type):
                    type_errors.append({
                        'index': idx,
                        'field': field,
                        'expected_type': expected_type.__name__,
                        'actual_type': type(item[field]).__name__,
                        'value': item[field]
                    })

    return {
        'type_error_count': len(type_errors),
        'type_errors': type_errors
    }
```

## Comprehensive Validation

```python
def comprehensive_validation(
    data: List[Dict],
    schema: BaseModel,
    required_fields: List[str],
    numeric_fields: List[str],
    unique_key_fields: List[str]
) -> Dict:
    """Run all validation checks"""

    report = {
        'total_items': len(data),
        'timestamp': datetime.now().isoformat()
    }

    # 1. Schema validation
    schema_result = validate_schema(data, schema)
    report['schema_validation'] = schema_result

    # 2. Completeness check
    completeness_result = check_completeness(data, required_fields)
    report['completeness'] = completeness_result

    # 3. Anomaly detection for numeric fields
    anomalies = {}
    for field in numeric_fields:
        anomalies[field] = detect_anomalies(data, field)
    report['anomalies'] = anomalies

    # 4. Duplicate detection
    duplicate_result = detect_duplicates(data, unique_key_fields)
    report['duplicates'] = duplicate_result

    # 5. Overall quality score
    quality_score = calculate_quality_score(
        schema_result['success_rate'],
        completeness_result['completeness_rate'],
        1 - duplicate_result['duplicate_count'] / len(data)
    )
    report['quality_score'] = quality_score

    # 6. Recommendations
    report['recommendations'] = generate_recommendations(report)

    return report

def calculate_quality_score(schema_score, completeness_score, uniqueness_score):
    """Calculate overall data quality score (0-1)"""
    weights = {
        'schema': 0.4,
        'completeness': 0.3,
        'uniqueness': 0.3
    }

    score = (
        schema_score * weights['schema'] +
        completeness_score * weights['completeness'] +
        uniqueness_score * weights['uniqueness']
    )

    return round(score, 3)

def generate_recommendations(report):
    """Generate actionable recommendations"""
    recommendations = []

    if report['quality_score'] < 0.8:
        recommendations.append({
            'severity': 'high',
            'message': f"Data quality ({report['quality_score']}) below threshold (0.8)",
            'action': 'Review and retry data collection'
        })

    if report['completeness']['incomplete_count'] > 0:
        recommendations.append({
            'severity': 'medium',
            'message': f"{report['completeness']['incomplete_count']} items have missing fields",
            'action': f"Check selectors for: {report['completeness']['incomplete_items'][0]['missing_fields']}"
        })

    if report['duplicates']['duplicate_count'] > 10:
        recommendations.append({
            'severity': 'medium',
            'message': f"{report['duplicates']['duplicate_count']} duplicate items found",
            'action': 'Enable deduplication in scraper'
        })

    return recommendations
```

## Usage Example

```python
# Define validation rules
product_schema = ProductSchema
required_fields = ['title', 'price', 'url', 'platform']
numeric_fields = ['price', 'review_count']
unique_keys = ['url']  # URLs should be unique

# Run validation
validation_report = comprehensive_validation(
    data=scraped_data,
    schema=product_schema,
    required_fields=required_fields,
    numeric_fields=numeric_fields,
    unique_key_fields=unique_keys
)

# Check quality
if validation_report['quality_score'] >= 0.8:
    print("✅ Data quality passed")
    # Proceed to next step
else:
    print("⚠️ Data quality issues detected:")
    for rec in validation_report['recommendations']:
        print(f"  [{rec['severity']}] {rec['message']}")
        print(f"  → Action: {rec['action']}")
```

## Output Example

```json
{
  "total_items": 100,
  "quality_score": 0.892,
  "schema_validation": {
    "valid_count": 95,
    "invalid_count": 5,
    "success_rate": 0.95
  },
  "completeness": {
    "complete_count": 90,
    "incomplete_count": 10,
    "completeness_rate": 0.9
  },
  "anomalies": {
    "price": {
      "anomaly_count": 3,
      "anomaly_rate": 0.03,
      "anomalies": [
        {"index": 42, "value": 0.01, "reason": "suspiciously_low"},
        {"index": 78, "value": 99999, "reason": "suspiciously_high"}
      ]
    }
  },
  "duplicates": {
    "duplicate_count": 8,
    "unique_count": 92
  },
  "recommendations": [
    {
      "severity": "medium",
      "message": "10 items have missing fields",
      "action": "Check selectors for: seller_name"
    }
  ]
}
```
```

### 4.6 Data Transformer Skill

**目标**: 清洗、转换、规范化数据

```markdown
---
name: data-transformer
description: Clean, normalize, and transform scraped data into standardized formats. Use after data collection and validation to prepare data for storage or delivery.
license: Apache 2.0
allowed-tools: [Read, Write]
---

# Data Transformer Skill

## Overview

To prepare scraped data for use, apply cleaning and transformation operations. Handles text normalization, format conversion, data enrichment, and schema mapping.

## Transformation Operations

### 1. Text Cleaning

```python
import re
import unicodedata

def clean_text(text: str) -> str:
    """Comprehensive text cleaning"""
    if not text:
        return ""

    # Normalize unicode
    text = unicodedata.normalize('NFKC', text)

    # Remove excessive whitespace
    text = re.sub(r'\s+', ' ', text)

    # Remove zero-width spaces
    text = text.replace('\u200b', '')

    # Trim
    text = text.strip()

    return text

def remove_html_tags(text: str) -> str:
    """Remove HTML tags from text"""
    return re.sub(r'<[^>]+>', '', text)

def normalize_whitespace(text: str) -> str:
    """Normalize all whitespace to single spaces"""
    return ' '.join(text.split())
```

### 2. Price Normalization

```python
def normalize_price(price_str: str, currency: str = 'CNY') -> Dict:
    """Extract and normalize price from various formats"""
    if not price_str:
        return None

    # Remove common currency symbols and text
    price_str = re.sub(r'[¥$€£￥元美元,\s]', '', price_str)

    # Extract numeric value
    match = re.search(r'(\d+\.?\d*)', price_str)
    if not match:
        return None

    value = float(match.group(1))

    return {
        'value': value,
        'currency': currency,
        'formatted': f'{currency} {value:.2f}'
    }

# Examples:
# "¥1,234.56" → {"value": 1234.56, "currency": "CNY", "formatted": "CNY 1234.56"}
# "$99.99" → {"value": 99.99, "currency": "USD", "formatted": "USD 99.99"}
```

### 3. Date Normalization

```python
from datetime import datetime
from dateutil import parser as date_parser
import pytz

def normalize_date(date_str: str, timezone: str = 'Asia/Shanghai') -> Dict:
    """Parse and normalize dates from various formats"""
    if not date_str:
        return None

    try:
        # Try automatic parsing
        dt = date_parser.parse(date_str)
    except:
        # Try custom patterns
        patterns = [
            (r'(\d{4})-(\d{2})-(\d{2})', '%Y-%m-%d'),
            (r'(\d{2})/(\d{2})/(\d{4})', '%m/%d/%Y'),
            (r'(\d{4})年(\d{1,2})月(\d{1,2})日', '%Y年%m月%d日'),
        ]

        for pattern, fmt in patterns:
            match = re.search(pattern, date_str)
            if match:
                dt = datetime.strptime(match.group(0), fmt)
                break
        else:
            return None

    # Localize to timezone
    tz = pytz.timezone(timezone)
    if dt.tzinfo is None:
        dt = tz.localize(dt)

    return {
        'datetime': dt.isoformat(),
        'timestamp': int(dt.timestamp()),
        'formatted': dt.strftime('%Y-%m-%d %H:%M:%S')
    }
```

### 4. URL Normalization

```python
from urllib.parse import urlparse, urljoin, urlunparse

def normalize_url(url: str, base_url: str = None) -> str:
    """Normalize URLs (handle relative paths, clean parameters, etc.)"""
    if not url:
        return None

    # Handle relative URLs
    if base_url and not url.startswith('http'):
        url = urljoin(base_url, url)

    # Parse URL
    parsed = urlparse(url)

    # Reconstruct clean URL (remove fragments)
    clean_url = urlunparse((
        parsed.scheme,
        parsed.netloc,
        parsed.path,
        parsed.params,
        parsed.query,
        ''  # Remove fragment
    ))

    return clean_url

def extract_domain(url: str) -> str:
    """Extract domain from URL"""
    parsed = urlparse(url)
    return parsed.netloc
```

### 5. Data Enrichment

```python
def enrich_product_data(item: Dict) -> Dict:
    """Add derived fields and metadata"""
    enriched = item.copy()

    # Add timestamp
    enriched['scraped_at'] = datetime.now().isoformat()

    # Extract domain from URL
    if 'url' in enriched:
        enriched['domain'] = extract_domain(enriched['url'])

    # Calculate price per unit if quantity available
    if 'price' in enriched and 'quantity' in enriched:
        enriched['price_per_unit'] = enriched['price'] / enriched['quantity']

    # Add price tier classification
    if 'price' in enriched:
        price_value = enriched['price']['value'] if isinstance(enriched['price'], dict) else enriched['price']
        enriched['price_tier'] = classify_price_tier(price_value)

    # Normalize brand name
    if 'brand' in enriched:
        enriched['brand_normalized'] = normalize_brand_name(enriched['brand'])

    return enriched

def classify_price_tier(price: float) -> str:
    """Classify product into price tiers"""
    if price < 100:
        return 'budget'
    elif price < 500:
        return 'mid-range'
    elif price < 2000:
        return 'premium'
    else:
        return 'luxury'
```

### 6. Schema Mapping

```python
def map_to_standard_schema(item: Dict, mapping: Dict[str, str]) -> Dict:
    """Map scraped data to standard schema"""
    mapped = {}

    for standard_field, source_field in mapping.items():
        # Handle nested fields (e.g., "price.value")
        if '.' in source_field:
            parts = source_field.split('.')
            value = item
            for part in parts:
                value = value.get(part) if isinstance(value, dict) else None
                if value is None:
                    break
        else:
            value = item.get(source_field)

        mapped[standard_field] = value

    return mapped

# Example usage:
jd_mapping = {
    'product_name': 'title',
    'product_price': 'price.value',
    'product_url': 'link',
    'seller': 'shop.name'
}

taobao_mapping = {
    'product_name': 'raw_title',
    'product_price': 'view_price',
    'product_url': 'detail_url',
    'seller': 'nick'
}

# Map different sources to uniform schema
jd_data_mapped = map_to_standard_schema(jd_data, jd_mapping)
taobao_data_mapped = map_to_standard_schema(taobao_data, taobao_mapping)
```

## Batch Transformation

```python
def transform_batch(
    data: List[Dict],
    transformations: List[callable]
) -> List[Dict]:
    """Apply multiple transformations to batch of data"""
    transformed_data = []

    for item in data:
        transformed_item = item.copy()

        # Apply each transformation
        for transform_fn in transformations:
            try:
                transformed_item = transform_fn(transformed_item)
            except Exception as e:
                print(f"Transformation error on item {item}: {e}")
                continue

        transformed_data.append(transformed_item)

    return transformed_data

# Example usage:
transformations = [
    lambda x: {**x, 'title': clean_text(x.get('title', ''))},
    lambda x: {**x, 'price': normalize_price(x.get('price', ''))},
    lambda x: enrich_product_data(x),
]

clean_data = transform_batch(scraped_data, transformations)
```

## Transformation Pipeline

```python
class TransformationPipeline:
    """Chainable transformation pipeline"""

    def __init__(self, data: List[Dict]):
        self.data = data
        self.history = []

    def clean_text_fields(self, fields: List[str]):
        """Clean specified text fields"""
        for item in self.data:
            for field in fields:
                if field in item:
                    item[field] = clean_text(item[field])
        self.history.append(f"clean_text_fields({fields})")
        return self

    def normalize_prices(self, price_field: str = 'price'):
        """Normalize price field"""
        for item in self.data:
            if price_field in item:
                item[price_field] = normalize_price(item[price_field])
        self.history.append(f"normalize_prices('{price_field}')")
        return self

    def deduplicate(self, key_fields: List[str]):
        """Remove duplicates based on key fields"""
        seen = set()
        unique_data = []

        for item in self.data:
            key = tuple(item.get(field) for field in key_fields)
            if key not in seen:
                seen.add(key)
                unique_data.append(item)

        self.data = unique_data
        self.history.append(f"deduplicate({key_fields})")
        return self

    def filter_by(self, condition: callable):
        """Filter items by condition"""
        self.data = [item for item in self.data if condition(item)]
        self.history.append(f"filter_by(custom_condition)")
        return self

    def enrich(self):
        """Enrich all items"""
        self.data = [enrich_product_data(item) for item in self.data]
        self.history.append("enrich()")
        return self

    def get_result(self):
        """Get transformed data"""
        return self.data

    def get_history(self):
        """Get transformation history"""
        return self.history

# Usage:
pipeline = TransformationPipeline(scraped_data)
clean_data = (pipeline
    .clean_text_fields(['title', 'description'])
    .normalize_prices('price')
    .deduplicate(['url'])
    .filter_by(lambda x: x.get('price', {}).get('value', 0) > 0)
    .enrich()
    .get_result())

print("Transformation history:", pipeline.get_history())
```

## Output Format Conversion

```python
def to_csv(data: List[Dict], output_path: str):
    """Convert to CSV"""
    import csv

    if not data:
        return

    fieldnames = data[0].keys()

    with open(output_path, 'w', newline='', encoding='utf-8') as f:
        writer = csv.DictWriter(f, fieldnames=fieldnames)
        writer.writeheader()
        writer.writerows(data)

def to_excel(data: List[Dict], output_path: str, sheet_name: str = 'Sheet1'):
    """Convert to Excel"""
    import pandas as pd

    df = pd.DataFrame(data)
    df.to_excel(output_path, sheet_name=sheet_name, index=False)

def to_json(data: List[Dict], output_path: str, indent: int = 2):
    """Convert to JSON"""
    import json

    with open(output_path, 'w', encoding='utf-8') as f:
        json.dump(data, f, ensure_ascii=False, indent=indent)
```
```

### 4.7 Table Writer Skill

**目标**: 将数据写入产品表格系统

```markdown
---
name: table-writer
description: Write data to user tables in the product database. Use as the final step to deliver collected and cleaned data to users. Supports append, replace, and upsert modes.
license: Apache 2.0
allowed-tools: [Bash, Read, Write]
---

# Table Writer Skill

## Overview

To deliver data to users' tables, use this skill. Handles writing to various table formats with conflict resolution, schema validation, and transaction support.

## Core Operations

### 1. Append Mode

```python
def write_append(
    table_name: str,
    data: List[Dict],
    add_timestamp: bool = True
) -> Dict:
    """Append data to existing table"""

    # Add timestamp if requested
    if add_timestamp:
        timestamp = datetime.now().isoformat()
        for item in data:
            item['created_at'] = timestamp

    # Connect to database
    conn = get_database_connection()
    cursor = conn.cursor()

    # Insert data
    success_count = 0
    failed_items = []

    for item in data:
        try:
            placeholders = ', '.join(['?'] * len(item))
            columns = ', '.join(item.keys())
            sql = f"INSERT INTO {table_name} ({columns}) VALUES ({placeholders})"

            cursor.execute(sql, list(item.values()))
            success_count += 1

        except Exception as e:
            failed_items.append({
                'item': item,
                'error': str(e)
            })

    conn.commit()
    conn.close()

    return {
        'mode': 'append',
        'table': table_name,
        'total_items': len(data),
        'success_count': success_count,
        'failed_count': len(failed_items),
        'failed_items': failed_items
    }
```

### 2. Replace Mode

```python
def write_replace(
    table_name: str,
    data: List[Dict],
    backup: bool = True
) -> Dict:
    """Replace all table contents"""

    conn = get_database_connection()
    cursor = conn.cursor()

    try:
        # Backup existing data if requested
        if backup:
            backup_name = f"{table_name}_backup_{datetime.now().strftime('%Y%m%d_%H%M%S')}"
            cursor.execute(f"CREATE TABLE {backup_name} AS SELECT * FROM {table_name}")

        # Clear existing data
        cursor.execute(f"DELETE FROM {table_name}")

        # Insert new data
        for item in data:
            placeholders = ', '.join(['?'] * len(item))
            columns = ', '.join(item.keys())
            sql = f"INSERT INTO {table_name} ({columns}) VALUES ({placeholders})"
            cursor.execute(sql, list(item.values()))

        conn.commit()

        return {
            'mode': 'replace',
            'table': table_name,
            'rows_deleted': cursor.rowcount,
            'rows_inserted': len(data),
            'backup_table': backup_name if backup else None
        }

    except Exception as e:
        conn.rollback()
        raise e

    finally:
        conn.close()
```

### 3. Upsert Mode

```python
def write_upsert(
    table_name: str,
    data: List[Dict],
    unique_keys: List[str]
) -> Dict:
    """Insert or update based on unique keys"""

    conn = get_database_connection()
    cursor = conn.cursor()

    inserted_count = 0
    updated_count = 0

    for item in data:
        # Check if record exists
        where_clause = ' AND '.join([f"{key} = ?" for key in unique_keys])
        where_values = [item[key] for key in unique_keys]

        cursor.execute(
            f"SELECT * FROM {table_name} WHERE {where_clause}",
            where_values
        )

        exists = cursor.fetchone() is not None

        if exists:
            # Update existing record
            set_clause = ', '.join([f"{k} = ?" for k in item.keys() if k not in unique_keys])
            update_values = [v for k, v in item.items() if k not in unique_keys]
            update_values.extend(where_values)

            cursor.execute(
                f"UPDATE {table_name} SET {set_clause} WHERE {where_clause}",
                update_values
            )
            updated_count += 1

        else:
            # Insert new record
            placeholders = ', '.join(['?'] * len(item))
            columns = ', '.join(item.keys())
            cursor.execute(
                f"INSERT INTO {table_name} ({columns}) VALUES ({placeholders})",
                list(item.values())
            )
            inserted_count += 1

    conn.commit()
    conn.close()

    return {
        'mode': 'upsert',
        'table': table_name,
        'inserted_count': inserted_count,
        'updated_count': updated_count,
        'total_processed': len(data)
    }
```

## Integration Examples

### Write to PostgreSQL

```python
import psycopg2
from psycopg2.extras import execute_values

def write_to_postgres(
    connection_string: str,
    table_name: str,
    data: List[Dict],
    mode: str = 'append'
) -> Dict:
    """Write data to PostgreSQL"""

    conn = psycopg2.connect(connection_string)
    cursor = conn.cursor()

    try:
        if mode == 'replace':
            cursor.execute(f"TRUNCATE TABLE {table_name}")

        # Bulk insert
        if data:
            columns = data[0].keys()
            values = [[item[col] for col in columns] for item in data]

            query = f"INSERT INTO {table_name} ({', '.join(columns)}) VALUES %s"
            execute_values(cursor, query, values)

        conn.commit()

        return {
            'status': 'success',
            'rows_inserted': len(data)
        }

    except Exception as e:
        conn.rollback()
        raise e

    finally:
        conn.close()
```

### Write to Google Sheets

```python
from google.oauth2 import service_account
from googleapiclient.discovery import build

def write_to_google_sheets(
    credentials_path: str,
    spreadsheet_id: str,
    sheet_name: str,
    data: List[Dict],
    mode: str = 'append'
) -> Dict:
    """Write data to Google Sheets"""

    # Authenticate
    credentials = service_account.Credentials.from_service_account_file(
        credentials_path,
        scopes=['https://www.googleapis.com/auth/spreadsheets']
    )

    service = build('sheets', 'v4', credentials=credentials)
    sheet = service.spreadsheets()

    # Prepare data
    headers = list(data[0].keys())
    rows = [[item.get(col, '') for col in headers] for item in data]

    # Write headers + data
    values = [headers] + rows

    if mode == 'replace':
        # Clear existing content
        sheet.values().clear(
            spreadsheetId=spreadsheet_id,
            range=f"{sheet_name}!A:Z"
        ).execute()

        # Write from A1
        range_name = f"{sheet_name}!A1"

    elif mode == 'append':
        # Append after last row
        range_name = f"{sheet_name}!A:A"

    result = sheet.values().update(
        spreadsheetId=spreadsheet_id,
        range=range_name,
        valueInputOption='RAW',
        body={'values': values}
    ).execute()

    return {
        'status': 'success',
        'updated_cells': result.get('updatedCells'),
        'updated_rows': result.get('updatedRows')
    }
```

### Write to Excel File

```python
import pandas as pd
from openpyxl import load_workbook

def write_to_excel(
    file_path: str,
    sheet_name: str,
    data: List[Dict],
    mode: str = 'append'
) -> Dict:
    """Write data to Excel file"""

    df_new = pd.DataFrame(data)

    if mode == 'replace' or not os.path.exists(file_path):
        # Create new or replace
        with pd.ExcelWriter(file_path, engine='openpyxl') as writer:
            df_new.to_excel(writer, sheet_name=sheet_name, index=False)

    elif mode == 'append':
        # Append to existing
        book = load_workbook(file_path)

        with pd.ExcelWriter(file_path, engine='openpyxl') as writer:
            writer.book = book

            if sheet_name in book.sheetnames:
                # Load existing data
                df_existing = pd.read_excel(file_path, sheet_name=sheet_name)
                df_combined = pd.concat([df_existing, df_new], ignore_index=True)
            else:
                df_combined = df_new

            # Remove old sheet if exists
            if sheet_name in book.sheetnames:
                del book[sheet_name]

            # Write combined data
            df_combined.to_excel(writer, sheet_name=sheet_name, index=False)

    return {
        'status': 'success',
        'file_path': file_path,
        'rows_written': len(data)
    }
```

## Transaction Support

```python
class TableTransaction:
    """Context manager for transactional writes"""

    def __init__(self, table_name: str, backup: bool = True):
        self.table_name = table_name
        self.backup = backup
        self.backup_name = None
        self.conn = None

    def __enter__(self):
        self.conn = get_database_connection()

        if self.backup:
            # Create backup
            cursor = self.conn.cursor()
            self.backup_name = f"{self.table_name}_txn_backup_{int(time.time())}"
            cursor.execute(f"CREATE TABLE {self.backup_name} AS SELECT * FROM {self.table_name}")

        return self

    def write(self, data: List[Dict], mode: str = 'append'):
        """Write data within transaction"""
        # Implementation similar to above
        pass

    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type is None:
            # Success: commit and drop backup
            self.conn.commit()
            if self.backup_name:
                cursor = self.conn.cursor()
                cursor.execute(f"DROP TABLE {self.backup_name}")
        else:
            # Error: rollback
            self.conn.rollback()
            if self.backup_name:
                # Restore from backup
                cursor = self.conn.cursor()
                cursor.execute(f"DELETE FROM {self.table_name}")
                cursor.execute(f"INSERT INTO {self.table_name} SELECT * FROM {self.backup_name}")
                self.conn.commit()

        self.conn.close()

# Usage:
with TableTransaction('price_monitoring', backup=True) as txn:
    txn.write(scraped_data, mode='append')
    # If any error occurs, changes are rolled back automatically
```

## Monitoring and Reporting

```python
def write_with_monitoring(
    table_name: str,
    data: List[Dict],
    mode: str = 'append'
) -> Dict:
    """Write data with detailed monitoring"""

    start_time = time.time()

    result = {
        'table': table_name,
        'mode': mode,
        'start_time': datetime.now().isoformat(),
        'total_items': len(data)
    }

    try:
        # Perform write
        write_result = write_append(table_name, data) if mode == 'append' else write_replace(table_name, data)

        result.update({
            'status': 'success',
            'duration_seconds': time.time() - start_time,
            **write_result
        })

        # Log success
        log_write_event(result)

        # Notify user
        notify_user(f"✅ Successfully wrote {len(data)} items to '{table_name}'")

    except Exception as e:
        result.update({
            'status': 'failed',
            'error': str(e),
            'duration_seconds': time.time() - start_time
        })

        # Log error
        log_write_event(result)

        # Notify user
        notify_user(f"❌ Failed to write to '{table_name}': {e}")

        raise

    return result
```
```

---

## 5. 核心组件实现指南

### 5.1 多模型 API 调用策略 ⭐⭐⭐

针对用户提到的模型（Claude Sonnet 4.5、ChatGPT 5、DeepSeek v3.1、Kimi K2），设计智能调用策略。

```python
class ModelRouter:
    """智能模型路由器"""

    def __init__(self):
        self.models = {
            'claude-sonnet-4.5': {
                'provider': 'anthropic',
                'strengths': ['reasoning', 'code', 'long_context'],
                'cost_per_1k_tokens': 0.015,
                'context_window': 200000,
                'speed': 'medium'
            },
            'gpt-5': {
                'provider': 'openai',
                'strengths': ['general', 'creative', 'fast'],
                'cost_per_1k_tokens': 0.03,
                'context_window': 128000,
                'speed': 'fast'
            },
            'deepseek-v3.1': {
                'provider': 'deepseek',
                'strengths': ['code', 'reasoning', 'cost_effective'],
                'cost_per_1k_tokens': 0.001,
                'context_window': 64000,
                'speed': 'fast'
            },
            'kimi-k2': {
                'provider': 'moonshot',
                'strengths': ['long_context', 'chinese', 'fast'],
                'cost_per_1k_tokens': 0.012,
                'context_window': 200000,
                'speed': 'fast'
            }
        }

    def select_model(self, task_type: str, context_size: int, priority: str = 'balanced') -> str:
        """
        根据任务类型、上下文大小和优先级选择最佳模型

        Args:
            task_type: 'planning', 'execution', 'review', 'data_processing'
            context_size: 预计上下文 token 数
            priority: 'speed', 'cost', 'quality', 'balanced'
        """

        # 任务类型 → 模型偏好
        task_preferences = {
            'planning': ['claude-sonnet-4.5', 'gpt-5'],  # 需要强推理能力
            'execution': ['deepseek-v3.1', 'gpt-5'],     # 需要代码执行能力
            'review': ['claude-sonnet-4.5', 'gpt-5'],    # 需要审查能力
            'data_processing': ['deepseek-v3.1', 'kimi-k2']  # 性价比优先
        }

        candidates = task_preferences.get(task_type, list(self.models.keys()))

        # 过滤掉上下文窗口不足的模型
        candidates = [
            model for model in candidates
            if self.models[model]['context_window'] >= context_size
        ]

        if not candidates:
            raise ValueError(f"No model can handle context size {context_size}")

        # 根据优先级排序
        if priority == 'speed':
            candidates.sort(key=lambda m: self.models[m]['speed'], reverse=True)
        elif priority == 'cost':
            candidates.sort(key=lambda m: self.models[m]['cost_per_1k_tokens'])
        elif priority == 'quality':
            # 质量优先：Claude > GPT-5 > DeepSeek > Kimi
            quality_order = ['claude-sonnet-4.5', 'gpt-5', 'deepseek-v3.1', 'kimi-k2']
            candidates.sort(key=lambda m: quality_order.index(m) if m in quality_order else 999)
        else:  # balanced
            # 综合评分
            def score_model(model_name):
                model = self.models[model_name]
                # 速度分 + 成本分（反比）+ 质量分
                speed_score = 10 if model['speed'] == 'fast' else 5
                cost_score = 10 / (model['cost_per_1k_tokens'] * 100)  # 成本越低分越高
                quality_score = quality_order.index(model_name) if model_name in quality_order else 0
                return speed_score + cost_score + quality_score

            candidates.sort(key=score_model, reverse=True)

        return candidates[0]

# 使用示例
router = ModelRouter()

# 规划阶段：需要强推理，选质量优先
planning_model = router.select_model('planning', context_size=50000, priority='quality')
# → 'claude-sonnet-4.5'

# 执行阶段：需要代码能力，平衡成本
execution_model = router.select_model('execution', context_size=20000, priority='balanced')
# → 'deepseek-v3.1' (性价比高)

# 数据处理：大量简单任务，成本优先
data_model = router.select_model('data_processing', context_size=10000, priority='cost')
# → 'deepseek-v3.1'
```

### 5.2 Agent-Model 映射配置

```yaml
# agent_model_config.yaml

master_agent:
  default_model: claude-sonnet-4.5  # 需要强协调能力
  fallback: [gpt-5, kimi-k2]
  priority: quality

planning_agent:
  default_model: claude-sonnet-4.5  # 需要强推理
  fallback: [gpt-5]
  priority: quality
  context_optimization: true  # 启用上下文压缩

execution_agent:
  default_model: deepseek-v3.1  # 性价比高
  fallback: [gpt-5, claude-sonnet-4.5]
  priority: balanced
  parallel_tasks: true  # 支持并行调用

review_agent:
  default_model: claude-sonnet-4.5  # 需要审查能力
  fallback: [gpt-5]
  priority: quality

data_agent:
  default_model: deepseek-v3.1  # 大量简单任务
  fallback: [kimi-k2]
  priority: cost

error_handler:
  default_model: kimi-k2  # 快速响应
  fallback: [gpt-5]
  priority: speed
```

### 5.3 成本优化策略

```python
class CostOptimizer:
    """成本优化器"""

    def __init__(self, monthly_budget: float = 1000.0):
        self.monthly_budget = monthly_budget
        self.current_month_spend = 0.0
        self.model_router = ModelRouter()

    def select_cost_aware_model(
        self,
        task_type: str,
        context_size: int,
        urgency: str = 'normal'
    ) -> str:
        """根据预算选择模型"""

        # 计算剩余预算百分比
        budget_remaining_pct = 1 - (self.current_month_spend / self.monthly_budget)

        # 根据预算和紧急程度调整优先级
        if urgency == 'high':
            priority = 'quality'  # 紧急任务不考虑成本
        elif budget_remaining_pct > 0.5:
            priority = 'balanced'  # 预算充足，平衡选择
        elif budget_remaining_pct > 0.2:
            priority = 'cost'  # 预算紧张，优先成本
        else:
            priority = 'cost'  # 预算告急，强制成本优先

        return self.model_router.select_model(task_type, context_size, priority)

    def estimate_cost(self, model_name: str, input_tokens: int, output_tokens: int) -> float:
        """估算调用成本"""
        model_info = self.model_router.models[model_name]
        cost_per_1k = model_info['cost_per_1k_tokens']

        total_tokens = input_tokens + output_tokens
        estimated_cost = (total_tokens / 1000) * cost_per_1k

        return estimated_cost

    def track_usage(self, model_name: str, input_tokens: int, output_tokens: int):
        """跟踪使用量"""
        cost = self.estimate_cost(model_name, input_tokens, output_tokens)
        self.current_month_spend += cost

        # 预算预警
        if self.current_month_spend / self.monthly_budget > 0.8:
            print(f"⚠️ Budget Alert: {self.current_month_spend / self.monthly_budget * 100:.1f}% used")

# 使用示例
optimizer = CostOptimizer(monthly_budget=1000.0)

# 选择成本感知的模型
model = optimizer.select_cost_aware_model('execution', context_size=15000, urgency='normal')

# 调用后跟踪使用
optimizer.track_usage(model, input_tokens=5000, output_tokens=1500)
```

### 5.4 Fallback 和重试策略

```python
class ResilientModelCaller:
    """支持 fallback 和重试的模型调用器"""

    def __init__(self, model_router: ModelRouter):
        self.model_router = model_router

    def call_with_fallback(
        self,
        primary_model: str,
        fallback_models: List[str],
        prompt: str,
        max_retries: int = 3
    ) -> Dict:
        """带 fallback 的模型调用"""

        models_to_try = [primary_model] + fallback_models

        for model_name in models_to_try:
            for attempt in range(max_retries):
                try:
                    print(f"Calling {model_name} (attempt {attempt + 1}/{max_retries})")

                    response = self._call_model(model_name, prompt)

                    return {
                        'success': True,
                        'model_used': model_name,
                        'attempt': attempt + 1,
                        'response': response
                    }

                except RateLimitError:
                    print(f"Rate limit hit for {model_name}, trying next model...")
                    break  # 跳到下一个模型

                except TimeoutError:
                    if attempt < max_retries - 1:
                        wait_time = 2 ** attempt  # 指数退避
                        print(f"Timeout, retrying in {wait_time}s...")
                        time.sleep(wait_time)
                    else:
                        print(f"Max retries reached for {model_name}")
                        break

                except Exception as e:
                    print(f"Error with {model_name}: {e}")
                    break

        # 所有模型都失败
        return {
            'success': False,
            'error': 'All models failed',
            'models_tried': models_to_try
        }

    def _call_model(self, model_name: str, prompt: str) -> str:
        """实际调用模型的方法"""
        model_info = self.model_router.models[model_name]
        provider = model_info['provider']

        if provider == 'anthropic':
            return self._call_anthropic(model_name, prompt)
        elif provider == 'openai':
            return self._call_openai(model_name, prompt)
        elif provider == 'deepseek':
            return self._call_deepseek(model_name, prompt)
        elif provider == 'moonshot':
            return self._call_moonshot(model_name, prompt)

    def _call_anthropic(self, model: str, prompt: str) -> str:
        """调用 Anthropic API"""
        import anthropic

        client = anthropic.Anthropic(api_key=os.environ.get("ANTHROPIC_API_KEY"))

        message = client.messages.create(
            model=model,
            max_tokens=4096,
            messages=[{"role": "user", "content": prompt}]
        )

        return message.content[0].text

    def _call_openai(self, model: str, prompt: str) -> str:
        """调用 OpenAI API"""
        import openai

        client = openai.OpenAI(api_key=os.environ.get("OPENAI_API_KEY"))

        response = client.chat.completions.create(
            model=model,
            messages=[{"role": "user", "content": prompt}]
        )

        return response.choices[0].message.content

    def _call_deepseek(self, model: str, prompt: str) -> str:
        """调用 DeepSeek API"""
        import requests

        response = requests.post(
            "https://api.deepseek.com/v1/chat/completions",
            headers={
                "Authorization": f"Bearer {os.environ.get('DEEPSEEK_API_KEY')}",
                "Content-Type": "application/json"
            },
            json={
                "model": model,
                "messages": [{"role": "user", "content": prompt}]
            }
        )

        response.raise_for_status()
        return response.json()['choices'][0]['message']['content']

    def _call_moonshot(self, model: str, prompt: str) -> str:
        """调用 Moonshot (Kimi) API"""
        import requests

        response = requests.post(
            "https://api.moonshot.cn/v1/chat/completions",
            headers={
                "Authorization": f"Bearer {os.environ.get('MOONSHOT_API_KEY')}",
                "Content-Type": "application/json"
            },
            json={
                "model": model,
                "messages": [{"role": "user", "content": prompt}]
            }
        )

        response.raise_for_status()
        return response.json()['choices'][0]['message']['content']
```

### 5.5 并行模型调用（多 Agent 场景）

```python
import asyncio
from concurrent.futures import ThreadPoolExecutor

class ParallelModelCaller:
    """并行调用多个模型（用于并行 Agents）"""

    def __init__(self, model_router: ModelRouter):
        self.model_router = model_router
        self.caller = ResilientModelCaller(model_router)

    async def call_agents_parallel(self, agent_configs: List[Dict]) -> List[Dict]:
        """并行调用多个 agents"""

        async def call_agent(config):
            """异步调用单个 agent"""
            return await asyncio.to_thread(
                self.caller.call_with_fallback,
                primary_model=config['model'],
                fallback_models=config.get('fallback', []),
                prompt=config['prompt']
            )

        # 并行执行所有 agent 调用
        results = await asyncio.gather(*[
            call_agent(config) for config in agent_configs
        ])

        return results

# 使用示例：并行启动 3 个 code-explorer agents
async def explore_codebase_parallel():
    caller = ParallelModelCaller(ModelRouter())

    agent_configs = [
        {
            'name': 'explorer-1',
            'model': 'claude-sonnet-4.5',
            'fallback': ['gpt-5'],
            'prompt': 'Find features similar to authentication and trace implementation'
        },
        {
            'name': 'explorer-2',
            'model': 'deepseek-v3.1',  # 性价比高，适合并行任务
            'fallback': ['claude-sonnet-4.5'],
            'prompt': 'Map the architecture and abstractions for user management'
        },
        {
            'name': 'explorer-3',
            'model': 'deepseek-v3.1',
            'fallback': ['kimi-k2'],
            'prompt': 'Analyze current implementation of session handling'
        }
    ]

    print("🚀 Launching 3 code-explorer agents in parallel...")
    results = await caller.call_agents_parallel(agent_configs)

    for i, result in enumerate(results):
        if result['success']:
            print(f"✅ Agent {i+1} completed using {result['model_used']}")
        else:
            print(f"❌ Agent {i+1} failed: {result['error']}")

    return results

# 运行
results = asyncio.run(explore_codebase_parallel())
```

---

由于篇幅限制，我将文档的其余部分（完整实现示例、部署、最佳实践）继续在下一个文件中完成。

