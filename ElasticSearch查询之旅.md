# 基础查询

`
> GET /openapiprod/openapilog/_search
{
  "query": {
    "match_all": {}
  },
  "size": 0,
  "aggs": {
    "apiid_max": {
      "stats": {
        "field": "total_cost_time"
      }
    }
  }
}

`