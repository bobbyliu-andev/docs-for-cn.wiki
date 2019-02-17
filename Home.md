# CHAPTER 0 Zillow API Testing

### Get demo data
```bash
# demo property 48749425 from zillow
http://www.zillow.com/webservice/GetUpdatedPropertyDetails.htm
?zws-id=X1-ZWz18559g9r3t7_2599m
&zpid=48749425
```
![Imgur](https://i.imgur.com/lQh1ZTxl.png)
### Get real data
    zpid=21411451
![Imgur](https://i.imgur.com/mxxMGBIl.png)


# CHAPTER 1 RETS/IDX

### [RETS Access](https://goo.gl/9pPkns)
1. ask for DD feed, data dictionary
2. three way data licensing agreement, me, Sharon, CRMLS
3. User-Agent credentials might needed
4. Call limit

### [RETS Library](https://goo.gl/5QVEE6)
RETS pulls raw data from MLS. To use it requires MLS to provide the following 3 info:

1. login url, such as *http://rets.mrmlsmatrix.com/rets/login.ashx*
2. username and password. Different than CRMLS login ones

Might need to sign a vendor agreement with the board, can and can't does with the data
Vendor fee might be charged
Server side burden, costs more than $5/month

### [Difference: MLS, IDX, RETS](https://goo.gl/AqTY3r)
IDX makes listing data public.

### [RETS M.D.](https://retsmd.com/)
RETS functions:

1. Rule what data can get
2. Get data and images

### [RESO certified MLS](https://www.reso.org/certificates-mls/)
CRMLS is certified. In details, we can pick data we will need

![Imgur](https://i.imgur.com/HZGCXdyl.png)

### [RESO - RETS Official](https://www.reso.org/specifications/)

### [RESO Java](https://goo.gl/uZAtte)

# CHAPTER 2 微信小程序 后端域名ICP备案注意事项
根据微信小程序[官方说明](https://developers.weixin.qq.com/miniprogram/dev/framework/ability/network.html), 后端域名需[ICP备案](http://kf.qq.com/faq/180123AZnmEZ180123zIFR3Q.html)，ICP官网网址点击[此处](http://www.miibeian.gov.cn)获取
## ICP备案流程
1. 找接入商，如[阿里ICP支持服务](https://www.alibabacloud.com/zh/icp)
2. 按阿里提供说明进行如下图所示6步

![Imgur](https://i.imgur.com/1CfRimO.png)

## 注意事项
1. 基本不支持海外注册域名备案，如未注册，建议在国内买域名，如[万网](https://wanwang.aliyun.com/)
2. ICP备案人需为域名注册人本人，由本人当面委托商代（接入商）
3. 如果购买服务器，务必选择**大陆**，香港也不行
4. 需准备通讯地址，以备接收邮件
5. 注册地座机，如北京公司需010座机

## Reference
Reference存于Google Drive, 国内小伙伴请翻墙，或在上面link中自行获取。Google Drive只是集中存放了一些需要下载的文件

[☁️ Google Drive 4 REF](https://drive.google.com/open?id=15Rua7ZsJbbsq_9pTuo5XZDlPx7QVv1Vn)