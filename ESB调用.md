API文档：https://paas-edu.bktencent.com/esb/api_docs/system/
代码示例
```
from blueking.component.shortcuts import get_client_by_request, get_client_by_user

# ESB接口调用默认需要提供登录态，如果不提供，则需要申请ESB开启白名单
client = get_client_by_user(user="xxx",**{"bk_token":"xxxx"})

client.cmsi.send_mail(receiver="wheelwang",title="邮件测试",content="测试内容")
```