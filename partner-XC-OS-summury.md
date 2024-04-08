### 信创主要有3个OS 
市占比例从大到小依次是UOS(统信） > KOS（麒麟） > NFS（方德）
### 状态：
![图片](https://github.com/boris-senscomm/XC/assets/145337199/68275730-e7e7-4782-8c7e-b0969e61f295)

### os 主要信息：
**UOS**
* 地址：北京市北京经济技术开发区科谷一街10号院12号楼18层
* 接口人：游志红（微信）
* 状态：5.10 已经inbox 
* module：v5.0


> > kernel5.10使用V13

> > kernel4.19用backport driver：https://gitlab.senscomm.com/robbie.jin/uos-4.19-backport-wifi

* 优先级：合作伙伴，不是客户
* 目标：inbox ,加入生态
* 重要时间节点：无
* image 路径 Q:\XC-boris\OS related
* uos kernel 4.19 适配sop ： Q:\XC-boris\OS related\UOS4.19适配SOP

**KOS**
* 地址：北京市海淀区北四环中路9号银谷大厦11楼1117
* 接口人：李志刚
* 状态：inbox 
* 当前进度：

> 1.   寄了两片module v5.0给kos 验证 --done
> 2.   修完code 中checkpatch 扫描出来的错误 -- done 
> 3.   kernel6.6 的适配 -- 进行中

* module：v5.0
* 驱动：v14
* 优先级：
* 目标：
* 重要时间节点：
* image 路径 Q:\XC-boris\OS related

**NFS**
* 地址：深圳
* 接口人：街道的风
* 状态：inbox
* 当前进度：inbox
* module：v5.10
* 驱动：V13
* 优先级：低
* image 路径:Q:\XC-boris\OS related
### OS 软件特性：
raw data path:  Q:\XC-boris\OS related

**UOS**
image | kernel | 适配
-- | -- | --
1060 | 4.19 | backport
1070 | 4.19 & 5.10 | backport  & 直接使用

**KOS**
image | kernel | 适配
-- | -- | --
2303 | 5.4 | 直接使用
2403 | 5.15 | 直接使用


image | kernel | 适配
-- | -- | --
s210 | 5.10 | 直接使用

