#WeChat Interface
gdanmaku-server provides a integrated wechat interface to help user easily integrate post danmaku function in their own wechat public platform.
##How to use it in your self-service gdanmaku-server
edit settings.py or settings_local.py ,find a variable called WECHAT_TOKEN and set it to your token.
```python
# WECHAT
WECHAT_TOKEN = "your token"
```
then log in your wechat public platform, set your wechat public account to develop mode in develop center, set server url to http://yourdomain:yourport/api/wechat , set Token same with WECHAT_TOKEN, then apply these settings.

![wechat platform](http://7sbxnl.com1.z0.glb.clouddn.com/QQ截图20150227120000.png)

now , you can use your own wechat public account as a poster.
