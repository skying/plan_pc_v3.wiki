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


# 行程助手3.0 API（第二部分：行程天详情）

## 获取一天的详情

**url**

/api/v3/oneday/getdaydetails

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 |
| :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 |
| 行程天id | oneday_id | int | YES | 2031 |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok",
  data: {
    "event_list": [{                // 事件列表 (包含交通、经典、酒店）
      "id": 7001,                   // 事件的唯一id
      "type": 3,                    // 事件类型（1.POI,2.酒店,3.交通)
      "group_id": 0,                // 联程交通、酒店的id
      "pid": 313,                   // 事件id
      "title": "塔克西姆广场",      // 事件标题
      "cn_name": "塔克西姆广场",    // 中文名
      "en_name": "Taksim Square",   // 英文名
      "lat": 48.858250,             // 事件纬度
      "lng": 2.294512,              // 事件经度
      "starthours": "10",           // 开始时间（时）
      "startminutes": "20",         // 开始时间（分）
      "endhours": "12",             // 结束时间（时）
      "endminutes": "30",           // 结束时间（分）
      "textsids": "3",              // 备注id, 就一个
      "currency": "TRY",            // 货币类型
      "spend": 15,                  // 单价
      "ticketcount": 2,             // 数量
      "href": "http://..."          // 如果是酒店，要有一个跳转链接
    }, {
      // ...
    }],
    "notes": [{      // 当日笔记(数组)
      "id": 13313,  // 笔记id
      // 当日笔记内容
      "message": "曾经我在北极生活了两百年，那里没有冰雪与火山，只有茂密的丛林与密密麻麻的小蚂蚁爬来爬去，最后只能在路边停下来休息了五百年，在那里我遇到了唐三藏，那个据说是我师傅的人，其实他并不是人，也不是神，因为如来佛祖后来给他封了个佛的称号，我认为佛只是一个称号的原因，与我的前世有关，我也不知道为什么我会有前世的记忆，至于在石头中呆了那么长时间是为什么，那只有石头知道了。",
      "images": [   // 笔记的图片
        "http://pic.qyer.com/album/user/1056/62/QElQRBwFY0A/index/200x133",
        "http://pic.qyer.com/album/user/1077/45/QElSRR4CYkk/index/200x133",
        "http://pic.qyer.com/album/user/1050/73/QElQQh0EY04/index/200x133",
        "http://pic.qyer.com/album/user/1068/92/QElTShMFZkk/index/200x133",
        "http://pic.qyer.com/album/user/1071/29/QElSQxgOYkA/index/200x133",
        "http://ad.qyer.com/www/images/d347124d366f708189f69bb65f3820b0.jpg"
      ]
    }, {
      // ...
    }]
  }
}
```

## 获取平均游玩时间

**url**

/api/v3/oneday/getplayhours

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 |
| :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 |
| 行程天id | oneday_id | int | YES | 1313 |

**返回**

```javascript
{
    "error_code": 0,
    "result": "ok",
    "data": 3.25  // 3.25 小时
}
```

## 获取交通信息

**url**

/api/v3/oneday/gettraffic

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 |
| :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 |
| 行程天id | oneday_id | string | YES | 2031 |
| 交通列表 | traffic | array | YES | [] |
| 出发地id | from_event_id | id | YES | 3819 |
| 出发地纬度 | start_lat | float | YES | 1.234567 |
| 出发地经度 | start_lng | float | YES | 1.234567 |
| 目的地id | to_event_id | id | YES | 3190 |
| 目的地纬度 | end_lat | float | YES | 1.234567 |
| 目的地经度 | end_lng | float | YES | 1.234567 |

**示例**
```javascript
{
  "plan_id": 18492812,
  "oneday_id": 2031,
  "traffic": [
    {
      "from_event_id": 3819, // 出发地id
      "start_lat": 1.234567, // 出发地纬度
      "start_lng": 1.234567, // 出发地经度
      "to_event_id": 3190,   // 目的地id
      "end_lat": 1.234567,   // 目的地纬度
      "end_lng": 1.234567    // 目的地经度
    },
    {
      // ...
    }
  ]
}
```

**返回**


```javascript
{
  "error_code": 0,
  "result": "ok",
  "data": [
    {
      // 交通类型： 1飞机、2火车、3巴士、4租车、5轮船、6其它
      // 更新：0默认、1飞机、2火车、3巴士、4租车、5轮船、6步行、7地铁
      "type": 0,
      "distance": 0.5, // 距离(km)
      "duration": 2    // 时间(min)
    },
    {
      // ...
    }
  ]
}
```
## 搜索城市

**url**

/api/v3/search/city

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 | 备注 |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 | |
| 行程天id | oneday_id | int | YES | 2031 | |
| 临近城市id | city_id | int | NO | 1331 | 如果关键字为空时提供 |
| 关键字 | keyword | string | YES | 神 | 关键字为空为‘猜你想去’ |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok",
  "data": [
    {
      "city_id": 109,        // 城市id
      "city_name": "罗马",    // 城市名
      "country_id": 381, // 国家id
      "country_name": "意大利" // 国家名
    },
    {
      // ...
    }
  ]
}
```


## 添加一个城市(或排序、删除)

**url**

/api/v3/oneday/updatecitylist

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 |
| :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 |
| 行程天id | oneday_id | string | YES | 2031 |
| 是否清空城市 | truncate | boolean | YES | false |
| 城市数组 | citys | array | YES | [] |
| 城市id | city_id | int | YES | 313 |
| 城市名 | city_name | string | YES | 罗马|

**示例**
```javascript
{
  "plan_id": 313,
  "oneday_id": 1331,
  "truncate": false,
  "citys": [
    {
      "tagid": 381,
      "name": "罗马",
      "type": ""
    },
    {
      "tagid": -1, // 自定义城市
      "name": "设计开发",
      "type": ""
    }
  ]
}
```

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok"
}
```


## 事件排序

**url**

/api/v3/oneday/reorderevents

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 |
| :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 |
| 行程天id | oneday_id | string | YES | 2031 |
| 事件数组 | onedayevent_obj | array | YES | [1373, 1313, 313] |
| 事件类型 | type | int | YES | 1 |
| 事件id | pid | int | YES | 123 |

**示例**
```javascript
{
  "plan_id": 1831,
  "oneday_id": 93813,
  "onedayevent_obj": [
    {"type": 1, "pid": 134},
    {"type": 2, "pid": 234},
    {"type": 3, "pid": 334}
  ]
}
```

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok"
}
```


## 移动事件到指定天（一个或多个）

**url**

/api/v3/oneday/moveevents

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 |
| :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 |
| 行程天id | oneday_id | string | YES | 2031 |
| 事件唯一id数组 | event_ids | array | YES | [283, 264, 251] |
| 目标行程天id | to_oneday_id | int | YES | 2030 |

**示例**
```javascript
{
  "plan_id": 18492812,
  "oneday_id": 2031,
  "to_oneday_id": 2030,
  "event_ids": [283, 264, 251]
}
```

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok"
}
```

## 删除事件（一个或多个，包括所有）

**url**

/api/v3/oneday/removeevents

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 |
| :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 |
| 行程天id | oneday_id | string | YES | 2031 |
| 事件唯一id数组 | event_ids | array | YES | [283, 264, 251] |

**示例**
```javascript
{
  "plan_id": 18492812,
  "oneday_id": 2031,
  "event_ids": [283, 264, 251]
}
```

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok"
}
```

## 添加当天笔记

**url**

/api/v3/note/add

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 |
| :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 |
| 行程天id | oneday_id | string | YES | 2031 |
| 笔记内容 | note | text | YES | |
| 笔记图片 | images | array | NO | ["http://xxx", ""] |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok",
  "data": 1313 // 笔记id
}
```

## 修改笔记

**url**

/api/v3/note/edit

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 |
| :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 |
| 行程天id | oneday_id | string | YES | 2031 |
| 笔记id | note_id | int | YES | 1331 |
| 笔记内容 | note | text | YES | |
| 笔记图片 | images | array | NO | ["http://xxx", ""] |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok"
}
```

## 删除当天笔记

**url**

/api/v3/note/delete

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 |
| :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 |
| 行程天id | oneday_id | string | YES | 2031 |
| 笔记id | note_id | int | YES | 1928 |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok"
}
```

## 搜索酒店

**url**

/api/v3/search/hotel

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 |
| :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 |
| 行程天id | oneday_id | string | YES | 2031 |
| 当天最后一个城市的id | city_id | int | YES | 1331 |
| 关键字 | keyword | string | YES | ibis |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok",
  "data": [
    {
      "hotel_id": 3819,                    // 酒店id
      "cn_name": "宜必思皇家酒店",      // 酒店名称
      "en_name": "Ibis Royal Hotel", // 酒店英文名
      "image": "http://qyer.com/xxx.xxx.jpg", // 缩略图
      "lat": 3.131343,               // 酒店纬度
      "lng": 32.13131,                // 酒店经度
      "city_name": "伊斯坦布尔" // 城市名
    },
    {
      // ...
    }
  ]
}
```


## 添加酒店

**url**

/api/v3/hotel/add

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 | 备注 |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 | |
| 行程天id | oneday_id | string | YES | 2031 | |
| 酒店对象 | hotel | object | --- | --- | --- |
| 酒店id | pid | int | YES | 283 | 如果是自定义酒店则不传 |
| 酒店中文名称 | cn_name | string | YES | 皇家酒店 |
| 酒店英文名称 | en_name | string | YES | Royal Hotel |
| 酒店图片 | pic | string | YES | http://qyer.com/xxx/yyy.jpg |
| 酒店地址 | useraddress | string | NO | | 自定义酒店地址 |
| 入住天索引 | inDay | int | YES | 134 | 对应天的oneday_id |
| 退房天索引 | outDay | int | YES | 133 | 对应天的oneday_id |
| 花费 | spend | float | YES | 289.99 | |
| 货币 | currency | string | YES | CNY | |
| 房间数 | counts | int | YES | 1 | |
| 地理位置类型 | positiontype | int | YES | 1 | (1. 默认, 2. 自定义 ) |
| 纬度 | lat | float | NO | 3.1415926 | 自定义酒店可选 |
| 经度 | lng | float | NO | -3.1415926 | 自定义酒店可选 |
| 备注 | note | object | NO |
| 备注文本 | note.content | text | NO |
| 备注图片 | note.images | array | NO |

**示例**
```javascript
{
  "hotel": {
    // 酒店对象内容...
  },
  "note": {
    "content": "今天煮饭吃",
    "images": [
      "http://xxx.xxx/sss.jpg"
    ]
  }
}
```

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok",
  "data": 1873    // 返回这条酒店纪录的唯一id
}
```

## 获取酒店详情(编辑用)

**url**

/api/v3/hotel/getdetail

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 | 备注 |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 | |
| 行程天id | oneday_id | string | YES | 2031 | |
| 事件id | event_id | int | YES | 283 | 已添加酒店记录的uid |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok",
  "data": {
    "id": 283,                              // 酒店id, 如果是自定义酒店则返回-1
    "cn_name": "皇家酒店",                  // 酒店中文名
    "en_name": "Royal Hotel",               // 酒店英文名
    "image": "http://qyer.com/xxx/yyy.jpg", // 酒店图片
    "useraddress": "#2 Wall-Street",        // 用户自定义酒店地址
    "oneday_id": 1313,                      // 入住天id
    "spend": 289.99,                        // 花费
    "currency": "CNY",                      // 货币
    "counts": 1,                             // 房间数
    "positiontype": 1,                     // 地理位置类型(1.默认, 2.自定义)
    "lat": 3.1415926,                       // 纬度
    "lng": 1.4147321,                       // 经度
    "note": {                               // 笔记
      "content": "晚上早点过去",
      "images": [
        "http://qyer.com/xxx/yyy.png",
        "http://qyer.com/mmm/nnn.png"
      ]
    }
  }
}
```

## 编辑酒店

**url**

/api/v3/hotel/edit

**参数(只比添加酒店的多了一个酒店纪录的唯一id)**

| 名称 | 字段 | 类型 | 必填 | 示例 | 备注 |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 | |
| 行程天id | oneday_id | string | YES | 2031 | |
| 酒店id | pid | int | YES | 283 | 如果是自定义酒店则传空 |
| 事件 | event_id | int | YES | 1873 | 要修改的这条记录的唯一id |
| 酒店中文名称 | cn_name | string | YES | 皇家酒店 |
| 酒店英文名称 | en_name | string | YES | Royal Hotel |
| 酒店地址 | useraddress | string | NO | | 自定义酒店 |
| 花费 | spend | float | YES | 289.99 | |
| 货币 | currency | string | YES | CNY | |
| 房间数 | counts | int | YES | 1 | |
| 地理位置类型 | positiontype | int | YES | 1 | (1. 默认, 2. 自定义 ) |
| 纬度 | lat | float | NO | 3.1415926 | 自定义酒店可选 |
| 经度 | lng | float | NO | -3.1415926 | 自定义酒店可选 |
| 备注 | note | object | NO |
| 备注文本 | note.content | text | NO |
| 备注图片 | note.images | array | NO |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok"
}
```

## 搜索游玩

**url**

/api/v3/search/poi

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 | |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 | |
| 行程天id | oneday_id | string | YES | 2031 | |
| 城市id | city_id | array | YES | 13 | |
| 关键字 | keyword | string | YES | ibis | 为空显示“猜你想去” |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok",
  "data": [
    {
      "id": 3431,                      // 游玩地id
      "cn_name": "香榭丽舍大街",          // 游玩地名称
      "en_name": "les Champs-Élysées", // 游玩地英文名
      "image": "http://qyer.com/xxx.jpg", // 缩略图
      "lat": 3.131343,                 // 游玩地纬度
      "lng": 32.13131,                  // 游玩地经度
      "city_name": "巴黎" // 城市名
    },
    {
      // ...
    }
  ]
}
```


## 添加游玩

**url**

/api/v3/poi/add

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 | 备注 |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 | |
| 行程天id | oneday_id | string | YES | 2031 | |
| 游玩对象 | poi | object | --- | --- | --- |
| 游玩地id | pid | int | YES | 283 | 如果是自定义游玩则传-1 |
| 游玩地中文名 | cn_name | string | YES | 是隆烹饪学校 | 如果是自定义, 写在此字段中 |
| 游玩地英文名 | en_name | string | YES | Silom Thai Cooking School | |
| 游玩地址 | address | string | NO | |
| 类型 | catetypeid | int | YES | 1 | 购物、体验。。。 |
| 开始时间(小时) | starthours | string | NO | 14 | |
| 开始时间(分钟) | startminutes | string | NO | 30 | |
| 结束时间(小时) | endhours | string | NO | 14 | |
| 结束时间(分钟) | endminutes | string | NO | 30 | |
| 花费 | spend | float | NO | 289.99 | |
| 货币 | currency | string | NO | CNY | |
| 数量 | counts | int | NO | 1 | |
| 地点类型 | positiontype | int | YES | 1 |  (1. 默认, 2. 自定义 ) |
| 用户自定义地址 | useraddress | string | NO | 华尔街2号 | |
| 纬度 | lat | float | NO | 3.1415926 | 自定义游玩可选 |
| 经度 | lng | float | NO | -3.1415926 | 自定义游玩可选 |
| 笔记 | note | object | NO | | |
| 笔记内容 | note.content | text | NO | | |
| 笔记图片 | note.images | array | NO | | |

**示例**
```javascript
{
  "poi": {
    // poi 对象...
  },
  "note": {
    "content": "今天煮饭吃",
    "images": [
      "http://xxx.xxx/sss.jpg"
    ]
  }
}
```

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok",
  "data": 8719    // 返回游玩的唯一id
}
```

## 获取游玩详情(用于编辑)

**url**

/api/v3/poi/getdetail

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 | 备注 |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 | |
| 行程天id | oneday_id | string | YES | 2031 | |
| 事件id | event_id | int | YES | 241 | |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok",
  "data": {
    "id": 283,                      // 游玩地id
    "title": "马克西姆广场",        // 标题
    "cn_name": "马克西姆广场",      // 中文名
    "en_name": "Maksmi Square",     // 英文名
    "address": "西长安街1号",       // 地址
    "catetypeid": 1,                // 类型
    "starthours": 14,               // 开始时间(小时)
    "startminutes": 30,             // 开始时间(分钟)
    "endhours": 16,                 // 结束时间(小时)
    "endminutes": 0,                // 结束时间(分钟)
    "spend": 289.99,                // 花费
    "currency": "EUR",              // 货币
    "counts": 1,                     // 数量
    "positiontype": 1,             // 地点类型(1.默认, 2.自定义)
    "lat": 3.1415926,               // 纬度
    "lng": 1.7324148,               // 经度
    "note": {                       // 笔记
      "content": "必须去的地方",
      "images": [
        "http://qyer.com/xxx/yyy.jpg",
        "http://qyer.com/mmm/nnn.jpg"
      ]
    }
  }
}
```

## 编辑游玩(保存)

**url**

/api/v3/poi/edit

**参数(只比添加游玩多了一个事件id)**

|| 名称 | 字段 | 类型 | 必填 | 示例 | 备注 |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 | |
| 行程天id | oneday_id | int | YES | 2031 | |
| 事件id | event_id | int | YES | 1031 | |
| 游玩对象 | poi | object | --- | --- | --- |
| 游玩地id | pid | int | YES | 283 | 如果是自定义游玩则传-1 |
| 游玩地中文名 | cn_name | string | YES | 是隆烹饪学校 | 如果是自定义, 写在此字段中 |
| 游玩地英文名 | en_name | string | YES | Silom Thai Cooking School | |
| 游玩地址 | address | string | NO | |
| 类型 | catetypeid | int | YES | 1 | 购物、体验。。。 |
| 开始时间(小时) | starthours | string | NO | 14 | |
| 开始时间(分钟) | startminutes | string | NO | 30 | |
| 结束时间(小时) | endhours | string | NO | 14 | |
| 结束时间(分钟) | endminutes | string | NO | 30 | |
| 花费 | spend | float | NO | 289.99 | |
| 货币 | currency | string | NO | CNY | |
| 数量 | counts | int | NO | 1 | |
| 地点类型 | positiontype | int | YES | 1 |  (1. 默认, 2. 自定义 ) |
| 用户自定义地址 | useraddress | string | NO | 华尔街2号 | |
| 纬度 | lat | float | NO | 3.1415926 | 自定义游玩可选 |
| 经度 | lng | float | NO | -3.1415926 | 自定义游玩可选 |
| 笔记 | note | object | NO | | |
| 笔记内容 | note.content | text | NO | | |
| 笔记图片 | note.images | array | NO | | |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok"
}
```

## 基于航班号自动填充剩余信息(沿用之前的API)

**url**

/api/flight.php?action=getflightinfo

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 |
| :-: | :-: | :-: | :-: | :-: |
| 航班号| flight_no | string | YES | MU7918 |
| 日期 | date | string | NO | 2015-2-1 |

**返回**


```javascript
{
  "error_code": 0,
  "result": "ok",
  "data": {
    "flight": "MU7917", // 航班号
    "departure": {
      "id"  : "8610",   // 出发城市id
      "city": "北京",    // 出发城市
      "time": "19:00"   // 出发时间
    },
    "arrival": {
      "id"  : "9527",   // 到达城市id
      "city": "甲米",    // 到达城市
      "time": "00:40",  // 到达时间
      "day" : 1         // 跨天, 0 - 当天, 1 - 次日, 2 - +2天...
    }
  }
}
```

## 搜索出发/到达站

**url**

/api/v3/search/station

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 | 备注 |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 184671 | |
| 行程天id | oneday_id | int | YES | 3918 | |
| 城市id | city_id | int | YES | 134 | |
| 交通类型 | tripmode | int | YES | 2 | |
| 关键字 | keyword | string | 巴士 | 如果为空, 则根据城市和交通类型猜测 |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok",
  "data": [{
    "id": 1831,
    "cn_name": "亚洲区长途巴士站",      // 中文名
    "en_name": "Asia Area Bus Station", // 英文名
    "lat": 1.23456,                     // 纬度
    "lng": 3.45678                      // 经度
  }, {
    // 另一个车站/机场
  }]
}
```

## 添加城际交通

**url**

/api/v3/traffic/add

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 | 备注 |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 184671 | |
| 行程天id | oneday_id | int | YES | 3918 | |
| 货币 | currency | string | YES | CNY | |
| 花费 | spend | float | YES | 50 | |
| 数量 | counts | int | YES | 2 | |
| 交通数组 | traffics | array | YES | [] | |
| 交通数组里的对象 | --- | --- | --- | --- | --- |
| 交通类型 | tripmode | int | YES | 1 | |
| 航班号 | traffic_number | string | NO | CZ679 | 如果是飞机, 则可选航班号 |
| 出发城市id | fromplaceid | int | YES | 1313 | |
| 出发城市名称 | fromplace | int | YES | 伊斯坦布尔 | |
| 出发站id | frompoiid | int | YES | 12313 | 如果为自定义地点则传-1 |
| 出发站名称 | frompoi | string | NO | 火焰巴士站 | 自定义地点需传参数 |
| 出发站地点类型 | frompositiontype | int | YES | 1 | (1. 默认, 2. 自定义) |
| 出发站纬度 | frompoilat | float | NO | 1.313413 | 如果为自定义地点才会有 |
| 出发站经度 | frompoilng | float | NO | 1.313413 | 如果为自定义地点才会有 |
| 到达城市id | toplaceid | int | YES | 2313 | |
| 到达城市名称 | toplace | int | YES | 罗马 | |
| 到达站id | topoiid | int | YES | 22313 | 如果为自定义地点则传-1 |
| 到达站名称 | topoi | string | NO | 飘雪巴士站 | 自定义地点需传参数 |
| 到达站地点类型 | topositiontype | int | YES | 1 | (1. 默认, 2. 自定义) |
| 到达站纬度 | topoilat | float | NO | 1.313413 | 如果为自定义地点才会有 |
| 到达站经度 | topoilng | float | NO | 1.313413 | 如果为自定义地点才会有 |
| 出发天 | fromday | int | YES | 381 | 传对应的onedayid |
| 出发时间(小时) | starthours | int | YES | 21 | |
| 出发时间(分钟) | startminutes | int | YES | 0 | |
| 到达天 | today | int | YES | 331 | 传对应的onedayid |
| 到达时间(小时) | endhours | int | YES | 7 | |
| 到达时间(分钟) | endminutes | int | YES | 30 | |
| 笔记 | note | object | --- | --- | --- |
| 笔记内容 | content | string |
| 笔记配图 | images | array |

**示例**

```javascript
{
  "plan_id": 184671,
  "oneday_id": 3918,
  "currency": "CNY",
  "price": 50,
  "count": 2,
  "traffics": [{
    "type": 1,
    "traffic_number": "CZ679",
    "fromplaceid": 1313,
    "fromplace": "伊斯坦布尔",
    "frompoiid": 12313,
    "frompoi": "火焰巴士站",
    "frompositiontype": 1,
    "toplaceid": 2313,
    "toplace": "罗马",
    "topoiid": 22313,
    "topoi": "飘雪巴士站",
    "topositiontype": 1,
    "frompoilat": 1.234567,
    "frompoilng": 1.234567,
    "topoilat": 1.234567,
    "topoilng": 1.234567,
    "fromday": 13891,
    "today": 37183,
    "starthours": 13,
    "startminutes": 20,
    "endhours": 20,
    "endminutes": 40
  }, {
    // 另一个交通
  }],
  "note": {
    "content": "中午早点过车站",
    "images": [
      "http://qyer.com/xxx/yyy.zzz.jpg",
      "http://qyer.com/xxx/yyy.zzz.jpg"
    ]
  }
}
```

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok",
  "data": {
    "group_id": 1341,      // 返回对应的交通group_id
    "traffic_ids": [333, 222, 111] // 对应交通的id数组
  }
}
```

## 获取交通详情(用于交通编辑)

**url**

/api/v3/traffic/get

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 | 备注 |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 184671 | |
| 行程天id | oneday_id | int | YES | 3918 | |
| 交通id | group_id | int | YES | 1341 | |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok",
  "data": {
    "currency": "USD",                    // 货币
    "spend": 280,                         // 花费
    "counts": 2,                          // 数量
    "traffics": [{
      "tripmode": 1,                      // 交通类型
      "traffic_number": "CZ679",          // 航班号(如果是飞机)
      "fromplaceid": 1313,                // 出发城市id
      "fromplace": "伊斯坦布尔",          // 出发城市名称
      "frompoiid": 12313,                 // 出发站id
      "frompoi": "火焰巴士站",            // 出发站名称
      "frompositiontype": 1,              // 出发站地点类型
      "toplaceid": 2313,                  // 到达城市id
      "toplace": "罗马",                  // 到达城市名称
      "topoiid": 22313,                   // 到达站id
      "topoi": "飘雪巴士站",              // 到达站名称
      "topositiontype": 1,                // 到达站地点类型
      "frompoilat": 1.234567,             // 出发站纬度
      "frompoilng": 1.234567,             // 出发站经度
      "topoilat": 1.234567,               // 到达站纬度
      "topoilng": 1.234567,               // 到达站经度
      "fromday": 13891,                   // 出发天
      "today": 37183,                     // 到达天
      "starthours": 13,                   // 出发时间(小时)
      "startminutes": 20,                 // 出发时间(分钟)
      "endhours": 20,                     // 到达时间(小时)
      "endminutes": 4                     // 到达时间(分钟)
    }, {
      // 另一个交通对象
    }]
  }
}
```

## 编辑城际交通

**url**

/api/v3/traffic/edit

**参数(只比添加交通多了交通group_id, 以及纪录id)**

| 名称 | 字段 | 类型 | 必填 | 示例 | 备注 |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 184671 | |
| 行程天id | oneday_id | int | YES | 3918 | |
| 交通group_id | group_id | int | YES | 13313| |
| 货币 | currency | string | YES | CNY | |
| 花费 | spend | float | YES | 50 | |
| 数量 | counts | int | YES | 2 | |
| 交通数组 | traffics | array | YES | [] | |
| 交通数组里的对象 | --- | --- | --- | --- | --- |
| 开始交通id | from_traffic_id | int | YES | 1234 | |
| 到达交通id | to_traffic_id | int | YES | 1313 | |
| 交通类型 | tripmode | int | YES | 1 | |
| 航班号 | traffic_number | string | NO | CZ679 | 如果是飞机, 则可选航班号 |
| 出发城市id | fromplaceid | int | YES | 1313 | |
| 出发城市名称 | fromplace | int | YES | 伊斯坦布尔 | |
| 出发站id | frompoiid | int | YES | 12313 | 如果为自定义地点则传-1 |
| 出发站名称 | frompoi | string | NO | 火焰巴士站 | 自定义地点需传参数 |
| 出发站地点类型 | frompositiontype | int | YES | 1 | (1. 默认, 2. 自定义) |
| 出发站纬度 | frompoilat | float | NO | 1.313413 | 如果为自定义地点才会有 |
| 出发站经度 | frompoilng | float | NO | 1.313413 | 如果为自定义地点才会有 |
| 到达城市id | toplaceid | int | YES | 2313 | |
| 到达城市名称 | toplace | int | YES | 罗马 | |
| 到达站id | topoiid | int | YES | 22313 | 如果为自定义地点则传-1 |
| 到达站名称 | topoi | string | NO | 飘雪巴士站 | 自定义地点需传参数 |
| 到达站地点类型 | topositiontype | int | YES | 1 | (1. 默认, 2. 自定义) |
| 到达站纬度 | topoilat | float | NO | 1.313413 | 如果为自定义地点才会有 |
| 到达站经度 | topoilng | float | NO | 1.313413 | 如果为自定义地点才会有 |
| 出发天 | fromday | int | YES | 381 | 传对应的onedayid |
| 出发时间(小时) | starthours | int | YES | 21 | |
| 出发时间(分钟) | startminutes | int | YES | 0 | |
| 到达天 | today | int | YES | 331 | 传对应的onedayid |
| 到达时间(小时) | endhours | int | YES | 7 | |
| 到达时间(分钟) | endminutes | int | YES | 30 | |
| 笔记 | note | object | --- | --- | --- |
| 笔记内容 | content | string |
| 笔记配图 | images | array |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok"
}
```
# 行程助手3.0 API（第三部分：推荐）

## 获取下一站城市TOP5

**url**

/api/v3/recommend/getcities

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 |
| :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 |
| 行程天id | oneday_id | int | YES | 2031 |
| 当前行程所有城市id数组 | city_ids | int | YES | [31, 45, 12, 94] |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok",
  "data": [{
    "city_id": 133,           // 城市id
    "cn_name": "洛杉矶",      // 中文名
    "en_name": "Los Angels",  // 英文名
    "percentage": 94          // 94% 前往
  }, {
    // 另一个城市
  }]
}
```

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
    "recommend": true,                                           // 是否小编推荐
    "desc": "白天逛一下经典的古城，每个景点之间步行即可到达...", // 小编点评
    "percentage": 80,                                            // 80%用户选择
    "days": [                             // 路线中的天数组，每个路线可能会有多天行程
      {                                   // 一天的行程
        "pois": [                         // 游玩地点
          {
            "id": 701,                    // 唯一id
            "title": "苏丹艾哈迈德广场",  // 名称
            "lat": 2.313441,              // 纬度
            "lng": 1.341344               // 经度
          },
          {
            // ...
          }
        ],
        "total_hours": 7,  // 游玩时间
        "total_cost": 450, // 一天总花费
        "currency": "CNY"  // 货币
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
      "recommend": true,                      // 是否必去地点
      "cn_name": "蓝色清真寺",                // 中文名
      "en_name": "Sultanahmet Mosque",        // 英文名
      "score": 8.9,                           // 评分
      "percentage": 96,                       // 96%的人选择
      "average_hours": 1,                     // 平均游玩时间
      "lat": 2.31344,                         // 纬度
      "lng": 1.31344,                         // 经度
      "user_id": 13441,                       // 评论的用户id
      "user_name": "Ip-man",                  // 评论的用户id
      "avatar": "http://qyer.com/xx/zz.jpg",  // 评论的用户头像
      "comment": "nice place!"                // 评论的内容
    },
    {
      // ...
    }
  ]
}
```

## 获取游玩地点详情(获取目的地poi详情)

**url**

/api/v3/poi/getpoidetail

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
    "pic": "http://qyer.com/xxx/xxx/xxx.jpg", // 缩略图
    "photo_count": 110,                        // 照片数量
    "isrecommend": 1,                          // 1 为必去
    "cn_name": "蓝色清真寺",                    // 中文名
    "en_name": "Sultanahmet Mosque",            // 英文名
    "grade": 8.9,                               // 评分
    "star1": 10,                                // 评1分的有10位用户
    "star2": 20,                                // 评2分的有20位用户
    "star3": 30,                                // 评3分的有30位用户
    "star4": 40,                                // 评4分的有40位用户
    "star5": 50,                                // 评5分的有50位用户
    "overall_rank": 2,                          // 排名:在xx城市(city_id)中的景点排名第2名
    "percentage": 96,                           // 96%的人选择
    "play_time": "1-2",                         // 平均游玩时间(1-2小时)
    "lat": 2.31344,                             // 纬度
    "lng": 1.31344,                             // 经度
    "introduction": "蓝色清镇市可以称之为伊斯坦布尔的地标式建筑...", // 简介
    "address": "Sultan Ahmet Mh., Torun Sk No:19", // 地址
    "wayto": "可选择搭乘T1在Sultanahmet站下车", // 路线
    "opentime": "8:00-18:00(每周五不得入内)", // 开放时间
    "price": "参观蓝色清真寺是免费的，在出口有一个捐款箱……", // 门票
    "phone": "+990-212-458-4983", // 电话号码
    "site": "www.bluemosque.com", // 网址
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
| 页码 | page | int | YES | 1 | 从1开始, 每页返回10条 |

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

| 名称 | 字段 | 类型 | 必填 | 示例 | 备注 |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 | |
| 行程天id | oneday_id | int | YES | 2031 | |
| 城市id | city_id | int | YES | 10938 | |
| 类型 | type | int | YES | 2 | 酒店、公寓、家庭旅馆等..., 0为全部 |
| 星级 | grade | int | YES | 5 | 0为全部 |
| 排序 | order | string | YES | price desc | selects, score, price, price desc |
| 页码 | page | int | YES | 0 | 从0开始, 每页10条 |
| 关键字 | keyword | string | NO | 家庭 | 有关键字则为搜索 |
| 范围 | range | int | YES | 1 | (1. 当前城市, 2. 全球) |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok",
  "data": {
    "city_count": 5,        // 当前城市酒店数量
    "global_count": 20,     // 全球酒店数量
    "list": [{
      "id": 193855, // 酒店id
      "cn_name": "费德斯老城酒店", // 中文名
      "en_name": "Fides Hotel Old City", // 英文名
      "score": 8.6, // 用户评分
      "grade": 3, // 酒店星级
      "currency": "CNY", // 货币
      "price": 855, // 参考价格
      "thread_num": 5, // 5篇游记中提到
      "plan_num": 21, // 21个行程中选择
      "lat": 1.313441, // 纬度
      "lng": 3.131313, // 经度
      "images": [ // 酒店图片(最多5个)
        "http://qyer.com/xxx/yyy/zzz.jpg",
        "http://qyer.com/xxx/yyy/zzz.jpg"
      ],
      "poi_local": [{
        "info": {
          "englishname": "Blue xxx",
          "chinesename": "蓝色清真寺"
        },
        "distance": 414
      }, {
        "info": {
          "englishname": "Blue xxx",
          "chinesename": "蓝色清真寺"
        },
        "distance": 414
      }],
      "wifi": false, // wifi (参考智能推荐酒店)
      "pickup": true, // 接机服务
      "parking": true, // 停车场
      "luggage": true, // 行李寄存
      "url": "http://booking.com/xxx?xxxx" // booking 链接
    }, {
      // 另一个推荐的酒店...
    }]
  }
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

## 获取备选列表

**url**

/ajax/getplanstuff

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 | 备注 |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 行程id | plan_id | int | YES | 18492812 | |
| 页码 | page | int | YES | 1 | 从1开始 |
| 每页数量 | limit | int | YES | 10 | 每页显示多少条 |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok",
  "data": [
    {
      "id": 184,                              // 唯一id
      "image": "http://qyer.com/xxx.xxx.jpg", // 缩略图
      "type": 1,                              // 类型：城市或者游玩
      "pid": 1313,                            // 游玩id
      "chinesename": "蓝色清真寺",            // 中文名
      "englishname": "Sultanahmet Mosque",    // 英文名
      "score": 8.9,                           // 评分
      "percentage": 96,                       // 96%的人选择
      "average_hours": 1,                     // 景点平均游玩时间
      "lat": 2.31344,                         // 纬度
      "lng": 1.31344                          // 经度
    },
    {
      "id": 184,                              // 唯一id
      "image": "http://qyer.com/xxx.xxx.jpg", // 缩略图
      "type": 2,                              // 类型：城市或者游玩
      "city_id": 133,                         // 城市id
      "chinesename": "首尔",                  // 中文名
      "englishname": "Seoul",                 // 英文名
      "score": 8.9,                           // 评分
      "percentage": 96,                       // 96%的人选择
      "average_days": 3,                      // 城市平均游玩天数
      "lat": 2.31344,                         // 纬度
      "lng": 1.31344                          // 经度
    }
  ]
}
```

## 删除备选(用老的)

**url**

/ajax.php?action=delplanstuff

**参数**

| 名称 | 字段 | 类型 | 必填 | 示例 |
| :-: | :-: | :-: | :-: | :-: |
| 行程id | planid | int | YES | 18492812 |
| 备选id | recordid | int | YES | 1947813 |

**返回**

```javascript
{
  "error_code": 0,
  "result": "ok"
}
```

## 搜索游玩/住宿

复用获取推荐游玩/住宿接口

