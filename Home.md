Welcome to the hbase-query wiki!

hbase 读写性能比较强悍，适合高并发写入的场景，但是聚合查询、过滤等比较麻烦。比如时序数据查询的场景，往往需要聚合和过滤，但是hbase没有提供一个现成的工具，opentsDB是一个很好的例子，可以值得借鉴，但是不够通用，它的表的设计，rowkey的设计完全是针对时序数据的，如果想把hbase当成mysql用呢？不够方便！ 因为mysql有很多orm框架，mybatis，hibernate等，很多web项目习惯将配置信息，meta信息等存到mysql，大家都养成了习惯。但是如果我们的项目环境就是需要hbase呢，比如在流分析，实时监控等系统里，hbase显然是最佳的选择，可以将hbase当做统一的数据存储层。
hbase有没有支持聚合的工具呢，也有，比如phoenix,支持sql，但是这个产品在公司一直处于没人维护的状态。

基于以上需求，我希望设计一个能支持类sql，可以做group by,order by,sum,max,avg,min,max或者topN的轻量hbase客户端，同时支持类似orm的功能，用户使用一张表，只需要定义一个类即可，表数据结构跟这个类对应起来，用户只需要定义，创建实例，不再需要关注这些数据怎么写到hbase，怎么读出来，查询query执行下去，希望能很快的得到聚合结果。

首先想到的就是基于coprocessor,公司的hbase版本一直都是基于0.94开发的，coprocessor跟96,98及以上版本的原理不太一致，网上找了一堆全是基于pb的，而0.94版本还是table.coprocessorExec那一套。

该项目的基本原理比较简单，核心是解决rs端聚合的问题。

