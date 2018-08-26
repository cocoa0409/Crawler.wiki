# 百度百科爬虫
## 目的
利用爬取到的百科页面文本替代维基百科，作为wiki-miner后端模型的训练资料。主要挖掘的是锚文本-链入页面标题文本的关系。
## 一、流程
1.	待爬url列表
2.	LinkExtractor提取待爬url，经过<自定义的process_links>对url处理
    1.	这里主要的问题是某些baike.baidu.com页面会302重定向到某些wapbaike.baidu.com。若不设置wapbaike的爬取规则将忽略此部分重定向页面，此process_links提取将wapbaike的链接转化为baike链接
    2.	尝试在process_links中走redis、mysql去重，效率低于pipeline去重，但可减少封ip风险
3.	待爬url列表中url生成request
4.	middleware 
    1.	加入了浏览器伪装中间件
5.	downloader下载，返回response
6.	response经过<自定义的pares函数>，Xpath正则提取（标题、url信息、页面文本）
7.	<自定义的pares函数> yield item
8.	item经过pipline
    1.	去重：经过MySqlPipeline，插入（标题、url信息）至MySql_pageinfo中根据插入语句返回值判断是否需要添加此页，或抛弃此页，不写入Json
    2.	保存：JsonLineExportPipeline写入Json
## 二、页面url的URLcode、URLid提取
1.	按行读取输出的JSON文件，或遍历MySql_pageinfo，提取（标题、url信息）
2.	处理url信息，提取topic与urlcode与urlid（urlid是指https://baike.baidu.com/item/302%E9%87%8D%E5%AE%9A%E5%90%91/5418890中的5418890；urlcode指%E9%87%8D%E5%AE%9A%E5%90%91）
3.	将（topic、urlcode、urlid(default '0')、urlid_int(default 0)）保存至MySql_pagesearch
## 三、TXT、XML文件生成
1.	新建TXT，写入开头格式
2.	按行读取输出的JSON文件，提取（标题、url信息、页面文本）
3.	将（标题）保存至MySql_pageremark，根据返回值判断是否已经输出/ 正则匹配force=1判断是否为消歧页
4.	若该（urlid，urlcode）未输出且不是消歧页（完整url不包含force=1）
    1.	正则匹配替换a/h2/h3，其间根据锚文本对应的url匹配对应的标题文本
    2.	未匹配上的（锚文本url）保存至MySql_pageunknown
5.	追加至TXT文件
6.	（可选）写入结尾格式
## 四、爬虫增量爬取规则
1.	目前仅利用MySqlPipeline中做到去重操作
2.	MySql_pageunknown中加入待爬url队列，运行爬虫。
3.	爬虫将写入MySql_pageinfo（与初始爬取同一张表)，写入Json文件（新随机名字的Json）
4.	爬取结束后，进行“URLcode、URLid提取”，写如MySql_pagesearch（同一张表)
5.	在上次未写入结尾的txt文件，进行步骤“TXT、XML文件生成”
6.	（可选）写入结尾格式
## 六、表结构
### pageinfo
> CREATE TABLE `pageinfo` ( `page_topic` varchar(150) NOT NULL COMMENT '百科页面标题', `page_url` varchar(1000) NOT NULL COMMENT '百科完整url', PRIMARY KEY (`page_url`) ) ENGINE=InnoDB DEFAULT CHARSET=utf8

### pagesearch
> CREATE TABLE `pagesearch` ( `page_topic` varchar(150) NOT NULL COMMENT '百科页面标题', `page_urlcode` varchar(750) NOT NULL COMMENT '百科urlcode', `page_urlid` varchar(30) NOT NULL COMMENT '百科urlid', `page_urlid_int` int(11) NOT NULL COMMENT '百科urlid_int型(可用cast)', UNIQUE KEY `urlid` (`page_urlcode`,`page_urlid`), KEY `int_urlid` (`page_urlid_int`) ) ENGINE=InnoDB DEFAULT CHARSET=utf8

### pageremark
> CREATE TABLE `pageremark` ( `page_topic` varchar(150) NOT NULL COMMENT '百科页面标题（用于记录是否输出到txt过）', `page_sort_index` int(11) NOT NULL COMMENT '百科urlid（用于记录是否输出到txt过）', PRIMARY KEY (`page_topic`) ) ENGINE=InnoDB DEFAULT CHARSET=utf8

### pageunknown
> CREATE TABLE `pageunknown` ( `page_url` varchar(1000) NOT NULL COMMENT '记录百科网页中链出无对应（urlcode,urlid）的锚文本', PRIMARY KEY (`page_url`) ) ENGINE=InnoDB DEFAULT CHARSET=utf8

## 七、遇到的坑
* 	baike.baidu.com某些网页有302重定向至wapbaike.baidu.com；若忽略重定向页将损失部分资料，所以重新设计了针对wapbaike.baidu.com页面解析的逻辑。由于wapbaike.baidu.com有手机端翻页设计。对wapbaike.com的爬取仅可得到data-page="0"的页面，所以需要通过对url的更改访问后几页。这样的解决是由不同的Request开始的，所以会各自输出到JSON中；需要JSON转TXT时拼接。
* 	同一百科页面可对应不同的url，例如https://baike.baidu.com/item/%E4%B8%96%E7%95%8C%E8%B4%B8%E6%98%93%E7%BB%84%E7%BB%87/150837?fromtitle=wto&fromid=9452与https://baike.baidu.com/item/%E4%B8%96%E7%95%8C%E8%B4%B8%E6%98%93%E7%BB%84%E7%BB%87/150837；这是由同义词导致的。但是只关注urlcode“%E4%B8%96%E7%95%8C%E8%B4%B8%E6%98%93%E7%BB%84%E7%BB%87”与urlid“150837”即可发现访问规则
* 	同一个urlcode可对应不同的urlid。歧义词问题例如：李娜（中国女子网球名将）与李娜（中国煤矿文工团青年歌唱家）
* 	在使用url检索（例如：https://baike.baidu.com/item/%E6%9D%8E%E5%A8%9C），某些网页会自动转跳至urlid最小的一个页面（https://baike.baidu.com/item/%E6%9D%8E%E5%A8%9C → 李娜（中国女子网球名将）），但是某些网页会仅转跳至消歧页（https://baike.baidu.com/item/%E5%88%98%E4%B9%89%E9%9A%86 → 刘义隆（消歧页）），这就造成了统计不准的问题。我发现大量指向“李娜”的链接中有一部分上下文语义并非指向“李娜（中国女子网球名将）”，这是百度的链接错误。

## 八、代码路径（Gitlab地址：/wangzhaoji/BaikeCrawler）
* 爬取的百科网页原始Json : 192.168.78.198:/mnt/disk2/wangzhaoji/repo/百度百科爬虫的原始Json汇总（未去重）.zip
* 爬虫逻辑 : /BaikeCrawler/spiders/baike_scrapy_CrawlSpider_forpage.py
* 提取URL信息的脚本 : /BaikeCrawler/source/DB_pagesearch_from_JSONs.py（提取URLcode与URLid至mysql的脚本，用于从JSON中保存的百科文本）
* 处理百科网页原始Json至wiki格式 : /BaikeCrawler/source/DB_TXT_PARSE.py（从Json中获取原始的链接信息，以链接信息查找URLcode与URLid字典，确定标题文本。并更换为wiki格式→[[锚文本|链入页面标题]]）

