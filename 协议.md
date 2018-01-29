## 基本需求
1. 数据上传
2. 获取配置文件
3. 图片上传
4. 设备信息更新

## 基本格式与交互逻辑
### 采集数据上传格式
* 采集器发送
```
{
	device_id: 'xxxxxx',
	device_config_id: 'xxxxxx',
	method: 'push_data',
	package: {
		'$acquisition_time': {
			'$user_define_key_name': {
				value: 'x'
			},
			'$user_define_key_name': {
				value: 'x'
			},
			...
		},
		'$acquisition_time': {
			'$user_define_key_name': {
				value: 'x'
			},
			'$user_define_key_name': {
				value: 'x'
			},
			...
		},
		...
	}
}
```
* 服务器回复
```
{
	device_id: 'xxxxxx',
	method: 'data_uploaded'
	ts: 1479798416
}
```
###控制数据请求格式
* 采集器发送
```
{
	device_id: 'xxxxxx',
	method: 'pull_param'
}
```
* 服务器回复
```
{
	device_id: 'xxxxxx',
	device_config_id: 'xxxxxx',
	method: 'push_param',
	config: {
		'$user_define_key_name': {
			name: 'AD1',
			unit: 'x',
			type: 'temperature',
			desc: '30dep temperature',
			max_v: 100,
			min_v: 0
		},
		'$user_define_key_name': {
			name: 'AD2',
			unit: 'x',
			type: 'temperature',
			desc: '30dep temperature',
			max_v: 100,
			min_v: 0
		},
		...
	},
	
	ts: 1479798416
}
```
* 采集器回复
```
{
	device_id: 'xxxxxx',
	method: 'param_updated'
}
```
###图片数据上传格式
* 采集器发送
```
{
	device_id: 'xxxxxx',
	device_config_id: 'xxxxxx',
	method: 'push_image',
	key: 'image',
	size: 2048,
	acquisition_time: 1479798416
}
```
size代表字节数
* 服务器回复
```
{
	device_id: 'xxxxxx',
	method: 'push_image_ready'
	ts: 1479798416
}
```
* 采集器发送图片内容，一包512字节，直到发送size==采集器通知的size,完毕后回复
```
{
	device_id: 'xxxxxx',
	method: 'image_uploaded',
	ts: 1479798416
}
```
* 采集器发送完毕了，需要告诉服务器关闭链接
```
{
	device_id: 'xxxxxx',
	method: 'close_connection',
}
```
图片文件保存路径为device_id/acquisition_time.jpg

### 采集器发送失败服务器统一回复格式
* 服务器回复
```
{
	method: 'failed',
	ts: 1479798416
}
```

### 采集器发送设备信息更新
* 采集器发送位置信息
```
{
        device_id: 'xxx',
        method:  'update_device_info',
        info: {
              lat: 21.0,
              lon: 112.0,
              alt: 100
        },
        ts : 1479798416
}
```

* 服务器回复信息
```
{
        device_id: 'xxx',
        method: 'updated_device_info',
        ts: 1479798416
}
```