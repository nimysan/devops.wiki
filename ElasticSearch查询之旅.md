# 基础查询
```
针对index openapiprod的type  openapilog做查询
GET /openapiprod/openapilog/_search  
{
  "query": { //匹配策略
    "match_all": {}
  },
  "size": 0, //hits返回数量数据
  "aggs": {  //统计分析
    "apiid_max": {//统计分析名称
      "stats": {//状态统计 avg/min/max 之类
        "field": "total_cost_time" //根据文档字段total_cost_time做统计分析
      }
    }
  }
}
```