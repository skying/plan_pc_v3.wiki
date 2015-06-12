# 行程助手3.0 API（第三部分：推荐）

## 获取推荐路线

**url**

/api/v3/recommend/getroutes

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 |
| :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 |
| 行程天id | oneday_id | int | YES | 2031 |
| 城市id | city_id | int | YES | 10938 |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok",
  "data": [{
    "title": "漫步老城路线",
    "recommend": true,                                      // 是否小编推荐
    "desc": "白天逛一下经典的古城，每个景点之间步行即可到达...",    // 小编点评
    "percentage": 80,                                       // 80%用户选择
    "days": [                                               // 路线中的天数组，每个路线可能会有多天行程
      { // 一天的行程
        "pois": [                       // 游玩地点
          {
            "id": 701,                    // 唯一id
            "title": "苏丹艾哈迈德广场",    // 名称
            "lat": 2.313441,             // 纬度
            "lng": 1.341344              // 经度
          },
          {
            // ...
          }
        ],
        "total_hours": 7, // 游玩时间
        "total_cost": 450, // 一天总花费
        "currency": "CNY" // 货币
      },
      {
        // 另一天
      },
      {
        // 又一天...
      }
    ]
  }, {
    // 另一个推荐的行程...
  }]
}
```

## 获取游玩地点

**url**

/api/v3/recommend/getpoilist

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 | 备注 |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 | |
| 行程天id | oneday_id | int | YES | 2031 | |
| 城市id | city_id | int | YES | 10938 | |
| 类型 | type | string | NO | 1,2,3 | 景点、美食、购物、体验、交通。如传0，则是全部 |
| 页码 | page | int | YES | 1 | 从1开始 |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok",
  "data": [
    {
      "id": 184,
      "image": "http://qyer.com/xxx.xxx.jpg", // 缩略图
      "recommend": true, // 是否必去地点
      "cn_name": "蓝色清真寺", // 中文名
      "en_name": "Sultanahmet Mosque", // 英文名
      "score": 8.9, // 评分
      "percentage": 96, // 96%的人选择
      "average_hours": 1, // 平均游玩时间
      "lat": 2.31344, // 纬度
      "lng": 1.31344 // 经度
    },
    {
      // ...
    }
  ]
}
```

## 获取游玩地点详情

**url**

/api/v3/poi/getdetail

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 |
| :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 |
| 行程天id | oneday_id | int | YES | 2031 |
| 城市id | city_id | int | YES | 10938 |
| 游玩地点id | poi_id | int | YES | 10938 |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok",
  "data": {
    "id": 184,
    "image": "http://qyer.com/xxx/xxx/xxx.jpg", // 缩略图
    "total_photos": 110, // 照片数量
    "recommend": true, // 是否必去地点
    "cn_name": "蓝色清真寺", // 中文名
    "en_name": "Sultanahmet Mosque", // 英文名
    "score": 8.9, // 评分
    "rank": 2, // 排名:在xx城市(city_id)中的景点排名第2名
    "percentage": 96, // 96%的人选择
    "average_hours": 1.5, // 平均游玩时间(1-2小时)
    "lat": 2.31344, // 纬度
    "lng": 1.31344, // 经度
    "desc": "蓝色清镇市可以称之为伊斯坦布尔的地标式建筑...", // 简介
    "address": "Sultan Ahmet Mh., Torun Sk No:19", // 地址
    "direction": "可选择搭乘T1在Sultanahmet站下车", // 路线
    "open_time": "8:00-18:00(每周五不得入内)", // 开放时间
    "ticket": "参观蓝色清真寺是免费的，在出口有一个捐款箱……", // 门票
    "telphone": "+990-212-458-4983", // 电话号码
    "website": "www.bluemosque.com", // 网址
    "tips": "大家最好从跑马场一侧进入..." // 小贴士
  }
}
```

## 获取游玩地点评论

**url**

/api/v3/poi/getcomments

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 | |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 | |
| 行程天id | oneday_id | int | YES | 2031 | |
| 城市id | city_id | int | YES | 10938 | |
| 游玩地点id | poi_id | int | YES | 10938 |
| 页码 | page | int | YES | 1 | 从1开始, 每页返回5条 |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok",
  "data": {
    "total": 226, // 总数
    "comments": [{    
      "user_id": 183133, // 用户id
      "user_name": "Yolanda", // 用户名
      "user_avatar": "http://qyer.com/xxx/xxx.jpg", // 用户头像
      "score": 4, // 评分
      "date": "2014-10-27", // 日期
      "content": "免费进入，但需要排队，女士需要包头巾……" // 评论内容
    }, {
      // ...
    }]
  }
}
```

## 获取推荐住宿

**url**

/api/v3/recommend/gethotels

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 |
| :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 |
| 行程天id | oneday_id | int | YES | 2031 |
| 城市id | city_id | int | YES | 10938 |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok",
  "data": [{    
    "id": 193855, // 酒店id
    "cn_name": "费德斯老城酒店", // 中文名
    "en_name": "Fides Hotel Old City", // 英文名
    "score": 8.6, // 用户评分
    "stars": 3, // 酒店星级
    "currency": "CNY", // 货币
    "price": 855, // 参考价格
    "metions": 5, // 5篇游记中提到
    "choosen": 21, // 21个行程中选择
    "lat": 1.313441, // 纬度
    "lng": 3.131313, // 经度
    "images": [ // 酒店图片(最多5个)
      "http://qyer.com/xxx/yyy/zzz.jpg",
      "http://qyer.com/xxx/yyy/zzz.jpg"
    ],
    "pois": [{
      "id": 133,
      "name": "蓝色清真寺",
      "distance": 515 // 距离，单位：m
    }, {
      "id": 1331,
      "name": "圣索非亚大教堂",
      "distance": 231
    }],
    "wifi": false, // wifi
    "pickup": true, // 接机服务
    "parking": true, // 停车场
    "luggage": true, // 行李寄存
    "link": "http://booking.com/xxx?xxxx" // booking 链接
  }, {
    // 另一个推荐的酒店...
  }]
}
```

## 获取推荐交通

**url**

/api/v3/recommend/gettraffics

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 |
| :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 |
| 行程天id | oneday_id | int | YES | 2031 |
| 出发城市id | start_city_id | int | YES | 10938 |
| 到达城市id | end_city_id | int | YES | 10419 |
| 出发时间 | date | string | YES | 2014-07-25 |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok",
  "data": [{    
    "type": 2, // 交通类型
    "percentage": 80, // 80%的人选择
    "hours": 5, // 平均耗时
    "times": 3, // 当天3班
    "currency": "CNY", // 货币
    "cost": 1920, // 花费
    "link": "http://qyer.com/xxx/yyy" // 时刻表、租车链接
  }, {
    // 另一个交通方案...
  }]
}
```

## 删除备选

**url**

/api/v3/recommend/removealter

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 |
| :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 |
| 行程天id | oneday_id | int | YES | 2031 |
| 备选id | alter_id | int | YES | 1947813 |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok"
}
```
