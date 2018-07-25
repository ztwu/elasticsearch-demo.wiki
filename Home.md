# elasticsearch restful-api接口

1,创建索引
curl -XPUT '172.31.17.2:9200/edmp-bigdata-test' -d '
{
    "settings": {
        "index.number_of_replicas": "0",
        "index.number_of_shards": "5"
    }
}'

2,创建类型
curl -XPUT '172.31.17.2:9200/edmp-bigdata-test/test/_mapping' -d '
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
curl -XPUT '172.31.17.2:9200/edmp-bigdata-test/test/' -d '
{
  "user_id": "003",
  "user_name": "ztwu3"
}'

4,查询文档
curl -XGET '172.31.17.2:9200/edmp-bigdata-test/test/1'

5,删除文档
curl -XDELETE '172.31.17.2:9200/edmp-bigdata-test/test/1'






