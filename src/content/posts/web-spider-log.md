---
title: 爬虫课设
published: 2026-11-23
description: requests → BeautifulSoup → BFS，robots.txt
tags:
  - 爬虫
  - Python
category: 记录
draft: false
---

这个课设还没写完。

现在的进度是：能抓、能解析、能用队列爬几页；合规检查写好了但还没有接进主流程。

## 现在写了：

Python 3.12，靠 `requests` + `beautifulsoup4` + `lxml`：

- `step1_fetch.py`：抓一个页面，存成 `data/sample_arxiv.html`
- `step2_parse.py`：从 HTML 里抽标题、作者、摘要、关键词、日期、PDF 链接
- `step3_crawl.py`：BFS 队列，去重，带限速
- `robots_policy.py`：把 `robots.txt` 的解析封成一个类（**还没接进爬虫**）
- `try_robots.py`：单独验证 `RobotFileParser` 的结果对不对


## 大概步骤


## step1：先把页面拿到手

```python
response = requests.get(url, headers=headers, timeout=10)
response.raise_for_status()
return response.text
```

## step2：解析arXiv的页面


```python
title = meta_content(soup, "citation_title")
authors = [
    t.get("content", "")
    for t in soup.select("meta[name='citation_author']")
]
```

## step3：队列和去重

```python
queue = deque([seed])
seen = {seed}
fetched = 0
while queue and fetched < max_pages:
    url = queue.popleft()
    if fetched > 0:
        time.sleep(delay)
    html = fetch_html(url)
    fetched += 1
    for link in extract_links(html, url):
        if link not in seen:
            seen.add(link)
            queue.append(link)
```

## robots.txt

用的是标准库的 `RobotFileParser`，按 host 缓存解析结果不然每抓一个页面都要重新下载一遍 `robots.txt`：

```python
class RobotsPolicy:
    def _get_parser(self, url):
        parts = urlsplit(url)
        host = parts.netloc
        if host not in self._parsers:
            rp = RobotFileParser()
            rp.set_url(f"{parts.scheme}://{host}/robots.txt")
            rp.read()
            self._parsers[host] = rp
        return self._parsers[host]
```



## 任务清单

- [x] 单页抓取 + 落盘
- [x] 单页解析：标题 / 作者 / 摘要 / 关键词 / 发布日期 / PDF 链接
- [x] BFS + URL 去重 + 限速
- [x] `robots.txt` 解析封装
- [ ] 把 `RobotsPolicy` 接进 `crawl()`
- [ ] 修出错不能中断整轮的bug
- [ ] 把结果存下来
- [ ] 写 `requirements.txt` 和 README

## 真的假的

为什么选arXiv呢因为最简单，里面的文章都是标准html，我原本想拿我们学校网站做实验的发现这网站的结构也太石山了到处都是空引用格式还不统一，我没心思和这玩意耗。

## 特别鸣谢

梁文锋

