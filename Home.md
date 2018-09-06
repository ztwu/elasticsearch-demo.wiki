# elasticsearch restful-api接口

1,创建索引
curl -XPUT '****:9200/edmp-bigdata-test' -d '
{
    "settings": {
        "index.number_of_replicas": "0",
        "index.number_of_shards": "5"
    }
}'

2,创建类型
curl -XPUT '****:9200/edmp-bigdata-test/test/_mapping' -d '
{
    "test": {
        "properties": {
            "user_id": {
                "type": "text"
            },
            "user_name": {
                "type": "text"
            }
        }
    }
}'

3,新建文档
--自定义_id
curl -XPUT '****:9200/edmp-bigdata-test/test/4' -d '
{
  "user_id": "004",
  "user_name": "ztwu4"
}'
curl -XPOST '****:9200/edmp-bigdata-test/test' -d '
{
  "user_id": "005",
  "user_name": "ztwu5"
}'

4,查询文档
curl -XGET '****:9200/edmp-bigdata-test/test/1'

5,删除文档-_id
curl -XDELETE '****:9200/edmp-bigdata-test/test/1'

6,删除文档-按查询结果
curl -XPOST '****:9200/edmp-bigdata-test/test/_delete_by_query' -d '
{
    "query":{
        "match":{
            "user_name":"ztwu2"
        }
    }
}'

7,更新文档
curl -XPUT '****:9200/edmp-bigdata-test/test/4' -d '
{
  "user_id": "0044",
  "user_name": "ztwu44"
}'
curl -XPOST '****:9200/edmp-bigdata-test/test/4/_update' -d '
{
    "doc":{
        "user_id": "00444",
        "user_name": "ztwu444"
    }
}'

8,更新文档-按查询结果
curl -XPOST '****:9200/edmp-bigdata-test/test/_update_by_query' -d '
{
    "query":{
        "term":{
            "user_name":"ztwu5"
        }
    }
}'

9,混合查询
curl -XGET '****:9200/edmp-bigdata-test/test/_mget' -d '{
    "docs":[
        {
            "_id":"AWTQXJ59J_r5Nu3bJl1H"
        },
        {
            "_id":"4"
        }
    ]
}'

10,批量操作
curl -XPOST '****:9200/_bulk' -d '{ "create" : { "_index" : "edmp-bigdata-test", "_type" : "test", "_id" : "10" } }\n
{ "user_id" : "ztwu01","user_name":"ztwu01" }\n'


11,查询语句
--match查询
--match是代表模糊匹配
curl -XPOST 'http://****:9200/edmp-bigdata-test/test/_search/' -d '{
"query":{"match":{"user_id":"002"}}}'

curl -XPOST 'http://****:9200/edmp-bigdata-test/test/_search/' -d '{
"query":{"match_all":{}}}'

--term查询
--term是代表完全匹配
curl -XPOST 'http://****:9200/edmp-bigdata-test/test/_search/' -d '{
"query":{"term":{"user_id":"002"}}}'

curl -XPOST 'http://****:9200/edmp-bigdata-test/test/_search/' -d '{
  "query": {
    "bool": {
      "must": [
        {
          "term": {
            "user_id": "002"
          }
        },
        {
          "term": {
            "user_name": "sdjia"
          }
        }
      ]
    }
  }
}'

curl -XPOST 'http://****:9200/edmp-bigdata-test/test/_search/' -d '{
  "query": {
    "bool": {
      "must_not": [
        {
          "term": {
            "user_id": "002"
          }
        },
        {
          "term": {
            "user_name": "sdjia"
          }
        }
      ]
    }
  }
}'

curl -XPOST 'http://****:9200/edmp-bigdata-test/test/_search/' -d '{
  "query": {
    "bool": {
      "should": [
        {
          "term": {
            "user_id": "002"
          }
        },
        {
          "term": {
            "user_id": "005"
          }
        }
      ]
    }
  }
}'

curl -XPOST 'http://****:9200/edmp-bigdata-test/test/_search/' -d '{
  "query": {
    "bool": {
      "filter": {
        "term": {
          "user_id": "005"
        }
      },
      "must":{
        "term":{
            "user_name":"ztwu5"
        }
      }
    }
  }
}'

复杂查询
curl -XPOST 'http://****:9200/edmp-bigdata-test/test/_search/' -d '{
  "query": {
    "bool": {
      "must": [
        {
          "term": {
            "school_term": "2018-1"
          }
        },
        {
          "term": {
            "school_id": "1010000001000003080"
          }
        }
      ],
      "must_not": [
        {
          "term": {
            "grade_code": "10"
          }
        },
        {
          "term": {
            "grade_code": "11"
          }
        }
      ],
      "filter": {
        "bool": {
          "should": {
            "term": {
              "subject_code": "01"
            }
          }
        }
      }
    }
  }
}'


12,聚合查询语句
curl -XPOST 'http://****:9200/edmp-bigdata-test/test/_search/' -d '
{
  "query": {
    "bool": {
      "must": [
        {
          "term": {
            "city_id": "1124"
          }
        },
        {
          "term": {
            "district_id": "all"
          }
        },
        {
          "term": {
            "school_id": "all"
          }
        }
      ]
    }
  },
  "aggs": {
    "group_by_state": {
      "terms": {
        "field": "exam_id",
        "order": {
          "avg_num": "desc"
        }
      },
      "aggs": {
        "avg_num": {
          "avg": {
            "field": "sch_num"
          }
        }
      }
    }
  },
  "sort": {
    "exam_id": {
      "order": "desc"
    }
  }
}'

13,新增type字段
curl -XPOST 'http://****:9200/edmp_bigdata_exam_dictionary/_mapping/dm_standard_union_exam/' -d '{
  "properties": {
    "school_term": {
      "type": "keyword"
    },
    "school_year": {
      "type": "keyword"
    }
  }
}'

14,指定字段查询
curl -XPOST 'http://****:9200/edmp_bigdata_test/test_demo/_search/' -d '{
  "stored_fields": [
    "test_store"
  ],
  "query": {
    "match_all": {}
  }
}'

15,查询字段高亮显示
curl -XPOST 'http://****:9200/edmp_bigdata_test/test_demo/_search/' -d '{
  "query": {
    "match_phrase": {
      "user_name": "ztwu01"
    }
  },
  "highlight": {
    "pre_tags": [
      "<b>"
    ],
    "post_tags": [
      "</b>"
    ],
    "fields": {
      "user_name": {}
    }
  }
}'

16,操作索引配置信息
查看：
curl -XGET http://****:9200/zhouls/_settings?pretty

操作不存在索引：
curl -XPUT '****:9200/liuch/' -d'{"settings":{"number_of_shards":3,"number_of_replicas":0}}'

操作已存在索引：
curl -XPUT '****:9200/zhouls/_settings' -d'{"index":{"number_of_replicas":1}}'

解锁集群索引
curl -H 'Content-Type: application/json' -XPUT 'http://172.31.17.2:9200/_all/_settings' -d'{"index.blocks.read_only_allow_delete": null}'

开启慢查询日志
查询慢于 10 秒输出一个 WARN 日志。
获取慢于 500 毫秒输出一个 DEBUG 日志。
索引慢于 5 秒输出一个 INFO 日志。
curl -H 'Content-Type: application/json' -XPUT 'http://****:9200/edmp_bigdata_exam_class_subject_report/_settings' -d'{
    "index.search.slowlog.threshold.query.warn" : "10s", 
    "index.search.slowlog.threshold.fetch.debug": "500ms", 
    "index.indexing.slowlog.threshold.index.info": "5s" 
}'

设置集群的慢查询日志级别
curl -H 'Content-Type: application/json' -XPUT 'http://****:9200/_cluster/_settings' -d'{
    "transient" : {
        "logger.index.search.slowlog" : "DEBUG", 
        "logger.index.indexing.slowlog" : "WARN" 
    } 
}'


