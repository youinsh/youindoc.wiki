<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [访问地址](#%E8%AE%BF%E9%97%AE%E5%9C%B0%E5%9D%80)
- [系统--百度富文本所需参数接口](#%E7%B3%BB%E7%BB%9F--%E7%99%BE%E5%BA%A6%E5%AF%8C%E6%96%87%E6%9C%AC%E6%89%80%E9%9C%80%E5%8F%82%E6%95%B0%E6%8E%A5%E5%8F%A3)
  - [参数](#%E5%8F%82%E6%95%B0)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B)
  - [返回](#%E8%BF%94%E5%9B%9E)
- [手机获取验证码](#%E6%89%8B%E6%9C%BA%E8%8E%B7%E5%8F%96%E9%AA%8C%E8%AF%81%E7%A0%81)
  - [参数](#%E5%8F%82%E6%95%B0-1)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-1)
  - [返回](#%E8%BF%94%E5%9B%9E-1)
- [用户自主注册企业后台账户](#%E7%94%A8%E6%88%B7%E8%87%AA%E4%B8%BB%E6%B3%A8%E5%86%8C%E4%BC%81%E4%B8%9A%E5%90%8E%E5%8F%B0%E8%B4%A6%E6%88%B7)
  - [参数](#%E5%8F%82%E6%95%B0-2)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-2)
  - [返回](#%E8%BF%94%E5%9B%9E-2)
- [企业用户后台登陆](#%E4%BC%81%E4%B8%9A%E7%94%A8%E6%88%B7%E5%90%8E%E5%8F%B0%E7%99%BB%E9%99%86)
  - [参数](#%E5%8F%82%E6%95%B0-3)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-3)
  - [返回](#%E8%BF%94%E5%9B%9E-3)
- [前台用户手机注册](#%E5%89%8D%E5%8F%B0%E7%94%A8%E6%88%B7%E6%89%8B%E6%9C%BA%E6%B3%A8%E5%86%8C)
  - [参数](#%E5%8F%82%E6%95%B0-4)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-4)
  - [返回](#%E8%BF%94%E5%9B%9E-4)
- [检测邮箱是否已经注册](#%E6%A3%80%E6%B5%8B%E9%82%AE%E7%AE%B1%E6%98%AF%E5%90%A6%E5%B7%B2%E7%BB%8F%E6%B3%A8%E5%86%8C)
  - [参数](#%E5%8F%82%E6%95%B0-5)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-5)
  - [返回](#%E8%BF%94%E5%9B%9E-5)
- [前台用户邮箱注册](#%E5%89%8D%E5%8F%B0%E7%94%A8%E6%88%B7%E9%82%AE%E7%AE%B1%E6%B3%A8%E5%86%8C)
  - [参数](#%E5%8F%82%E6%95%B0-6)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-6)
  - [返回](#%E8%BF%94%E5%9B%9E-6)
- [前台用户手机登陆](#%E5%89%8D%E5%8F%B0%E7%94%A8%E6%88%B7%E6%89%8B%E6%9C%BA%E7%99%BB%E9%99%86)
  - [参数](#%E5%8F%82%E6%95%B0-7)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-7)
  - [返回](#%E8%BF%94%E5%9B%9E-7)
- [前台用户用户名密码登陆](#%E5%89%8D%E5%8F%B0%E7%94%A8%E6%88%B7%E7%94%A8%E6%88%B7%E5%90%8D%E5%AF%86%E7%A0%81%E7%99%BB%E9%99%86)
  - [参数](#%E5%8F%82%E6%95%B0-8)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-8)
  - [返回](#%E8%BF%94%E5%9B%9E-8)
- [根据用户token获取用户信息](#%E6%A0%B9%E6%8D%AE%E7%94%A8%E6%88%B7token%E8%8E%B7%E5%8F%96%E7%94%A8%E6%88%B7%E4%BF%A1%E6%81%AF)
  - [参数](#%E5%8F%82%E6%95%B0-9)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-9)
  - [返回](#%E8%BF%94%E5%9B%9E-9)
- [用户--更改用户昵称和头像](#%E7%94%A8%E6%88%B7--%E6%9B%B4%E6%94%B9%E7%94%A8%E6%88%B7%E6%98%B5%E7%A7%B0%E5%92%8C%E5%A4%B4%E5%83%8F)
  - [参数](#%E5%8F%82%E6%95%B0-10)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-10)
  - [返回](#%E8%BF%94%E5%9B%9E-10)
- [用户--修改密码](#%E7%94%A8%E6%88%B7--%E4%BF%AE%E6%94%B9%E5%AF%86%E7%A0%81)
  - [参数](#%E5%8F%82%E6%95%B0-11)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-11)
  - [返回](#%E8%BF%94%E5%9B%9E-11)
- [用户--企业--创建或者修改营业执照](#%E7%94%A8%E6%88%B7--%E4%BC%81%E4%B8%9A--%E5%88%9B%E5%BB%BA%E6%88%96%E8%80%85%E4%BF%AE%E6%94%B9%E8%90%A5%E4%B8%9A%E6%89%A7%E7%85%A7)
  - [参数](#%E5%8F%82%E6%95%B0-12)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-12)
  - [返回](#%E8%BF%94%E5%9B%9E-12)
- [用户--企业-查看自己企业营业执照信息](#%E7%94%A8%E6%88%B7--%E4%BC%81%E4%B8%9A-%E6%9F%A5%E7%9C%8B%E8%87%AA%E5%B7%B1%E4%BC%81%E4%B8%9A%E8%90%A5%E4%B8%9A%E6%89%A7%E7%85%A7%E4%BF%A1%E6%81%AF)
  - [参数](#%E5%8F%82%E6%95%B0-13)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-13)
  - [返回](#%E8%BF%94%E5%9B%9E-13)
- [创建频道](#%E5%88%9B%E5%BB%BA%E9%A2%91%E9%81%93)
  - [参数](#%E5%8F%82%E6%95%B0-14)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-14)
  - [返回](#%E8%BF%94%E5%9B%9E-14)
- [频道--获取频道简单列表（名称和id）](#%E9%A2%91%E9%81%93--%E8%8E%B7%E5%8F%96%E9%A2%91%E9%81%93%E7%AE%80%E5%8D%95%E5%88%97%E8%A1%A8%E5%90%8D%E7%A7%B0%E5%92%8Cid)
  - [参数](#%E5%8F%82%E6%95%B0-15)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-15)
  - [返回](#%E8%BF%94%E5%9B%9E-15)
- [一键复制频道，get列出所有频道](#%E4%B8%80%E9%94%AE%E5%A4%8D%E5%88%B6%E9%A2%91%E9%81%93get%E5%88%97%E5%87%BA%E6%89%80%E6%9C%89%E9%A2%91%E9%81%93)
  - [参数](#%E5%8F%82%E6%95%B0-16)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-16)
  - [返回](#%E8%BF%94%E5%9B%9E-16)
- [复制频道](#%E5%A4%8D%E5%88%B6%E9%A2%91%E9%81%93)
  - [参数](#%E5%8F%82%E6%95%B0-17)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-17)
  - [返回](#%E8%BF%94%E5%9B%9E-17)
- [后台首页频道列表](#%E5%90%8E%E5%8F%B0%E9%A6%96%E9%A1%B5%E9%A2%91%E9%81%93%E5%88%97%E8%A1%A8)
  - [参数](#%E5%8F%82%E6%95%B0-18)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-18)
  - [返回](#%E8%BF%94%E5%9B%9E-18)
- [后台首页左侧账户信息](#%E5%90%8E%E5%8F%B0%E9%A6%96%E9%A1%B5%E5%B7%A6%E4%BE%A7%E8%B4%A6%E6%88%B7%E4%BF%A1%E6%81%AF)
  - [参数](#%E5%8F%82%E6%95%B0-19)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-19)
  - [返回](#%E8%BF%94%E5%9B%9E-19)
- [后台-首页-左侧数据概况](#%E5%90%8E%E5%8F%B0-%E9%A6%96%E9%A1%B5-%E5%B7%A6%E4%BE%A7%E6%95%B0%E6%8D%AE%E6%A6%82%E5%86%B5)
  - [参数](#%E5%8F%82%E6%95%B0-20)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-20)
  - [返回](#%E8%BF%94%E5%9B%9E-20)
- [后台--获取推流密钥](#%E5%90%8E%E5%8F%B0--%E8%8E%B7%E5%8F%96%E6%8E%A8%E6%B5%81%E5%AF%86%E9%92%A5)
  - [参数](#%E5%8F%82%E6%95%B0-21)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-21)
  - [返回](#%E8%BF%94%E5%9B%9E-21)
- [生成二维码](#%E7%94%9F%E6%88%90%E4%BA%8C%E7%BB%B4%E7%A0%81)
  - [参数](#%E5%8F%82%E6%95%B0-22)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-22)
  - [返回](#%E8%BF%94%E5%9B%9E-22)
- [后台首页频道详情](#%E5%90%8E%E5%8F%B0%E9%A6%96%E9%A1%B5%E9%A2%91%E9%81%93%E8%AF%A6%E6%83%85)
  - [参数](#%E5%8F%82%E6%95%B0-23)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-23)
  - [返回](#%E8%BF%94%E5%9B%9E-23)
- [后台频道控制-设置频道参数](#%E5%90%8E%E5%8F%B0%E9%A2%91%E9%81%93%E6%8E%A7%E5%88%B6-%E8%AE%BE%E7%BD%AE%E9%A2%91%E9%81%93%E5%8F%82%E6%95%B0)
  - [参数](#%E5%8F%82%E6%95%B0-24)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-24)
  - [返回](#%E8%BF%94%E5%9B%9E-24)
- [文档-上传文档后进行转换](#%E6%96%87%E6%A1%A3-%E4%B8%8A%E4%BC%A0%E6%96%87%E6%A1%A3%E5%90%8E%E8%BF%9B%E8%A1%8C%E8%BD%AC%E6%8D%A2)
  - [参数](#%E5%8F%82%E6%95%B0-25)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-25)
  - [返回](#%E8%BF%94%E5%9B%9E-25)
- [文档-根据频道id获取频道的所有文档](#%E6%96%87%E6%A1%A3-%E6%A0%B9%E6%8D%AE%E9%A2%91%E9%81%93id%E8%8E%B7%E5%8F%96%E9%A2%91%E9%81%93%E7%9A%84%E6%89%80%E6%9C%89%E6%96%87%E6%A1%A3)
  - [参数](#%E5%8F%82%E6%95%B0-26)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-26)
  - [返回](#%E8%BF%94%E5%9B%9E-26)
- [文档-删除文档](#%E6%96%87%E6%A1%A3-%E5%88%A0%E9%99%A4%E6%96%87%E6%A1%A3)
  - [参数](#%E5%8F%82%E6%95%B0-27)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-27)
  - [返回](#%E8%BF%94%E5%9B%9E-27)
- [文档-设置文档为当前频道使用](#%E6%96%87%E6%A1%A3-%E8%AE%BE%E7%BD%AE%E6%96%87%E6%A1%A3%E4%B8%BA%E5%BD%93%E5%89%8D%E9%A2%91%E9%81%93%E4%BD%BF%E7%94%A8)
  - [参数](#%E5%8F%82%E6%95%B0-28)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-28)
  - [返回](#%E8%BF%94%E5%9B%9E-28)
- [文档-设置文档当前所在页码](#%E6%96%87%E6%A1%A3-%E8%AE%BE%E7%BD%AE%E6%96%87%E6%A1%A3%E5%BD%93%E5%89%8D%E6%89%80%E5%9C%A8%E9%A1%B5%E7%A0%81)
  - [参数](#%E5%8F%82%E6%95%B0-29)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-29)
  - [返回](#%E8%BF%94%E5%9B%9E-29)
- [文档-根据文档id获取文档详细信息](#%E6%96%87%E6%A1%A3-%E6%A0%B9%E6%8D%AE%E6%96%87%E6%A1%A3id%E8%8E%B7%E5%8F%96%E6%96%87%E6%A1%A3%E8%AF%A6%E7%BB%86%E4%BF%A1%E6%81%AF)
  - [参数](#%E5%8F%82%E6%95%B0-30)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-30)
  - [返回](#%E8%BF%94%E5%9B%9E-30)
- [统计-查看观看量](#%E7%BB%9F%E8%AE%A1-%E6%9F%A5%E7%9C%8B%E8%A7%82%E7%9C%8B%E9%87%8F)
  - [参数](#%E5%8F%82%E6%95%B0-31)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-31)
  - [返回](#%E8%BF%94%E5%9B%9E-31)
- [统计-增加浏览量](#%E7%BB%9F%E8%AE%A1-%E5%A2%9E%E5%8A%A0%E6%B5%8F%E8%A7%88%E9%87%8F)
  - [参数](#%E5%8F%82%E6%95%B0-32)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-32)
  - [返回](#%E8%BF%94%E5%9B%9E-32)
- [统计-点赞数量](#%E7%BB%9F%E8%AE%A1-%E7%82%B9%E8%B5%9E%E6%95%B0%E9%87%8F)
  - [参数](#%E5%8F%82%E6%95%B0-33)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-33)
  - [返回](#%E8%BF%94%E5%9B%9E-33)
- [统计-增加点赞次数](#%E7%BB%9F%E8%AE%A1-%E5%A2%9E%E5%8A%A0%E7%82%B9%E8%B5%9E%E6%AC%A1%E6%95%B0)
  - [参数](#%E5%8F%82%E6%95%B0-34)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-34)
  - [返回](#%E8%BF%94%E5%9B%9E-34)
- [统计分享---添加通过分享进入的用户记录](#%E7%BB%9F%E8%AE%A1%E5%88%86%E4%BA%AB---%E6%B7%BB%E5%8A%A0%E9%80%9A%E8%BF%87%E5%88%86%E4%BA%AB%E8%BF%9B%E5%85%A5%E7%9A%84%E7%94%A8%E6%88%B7%E8%AE%B0%E5%BD%95)
  - [参数](#%E5%8F%82%E6%95%B0-35)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-35)
  - [返回](#%E8%BF%94%E5%9B%9E-35)
  - [返回](#%E8%BF%94%E5%9B%9E-36)
- [分享-首页页面分享生成图片参数，前端需组成图片](#%E5%88%86%E4%BA%AB-%E9%A6%96%E9%A1%B5%E9%A1%B5%E9%9D%A2%E5%88%86%E4%BA%AB%E7%94%9F%E6%88%90%E5%9B%BE%E7%89%87%E5%8F%82%E6%95%B0%E5%89%8D%E7%AB%AF%E9%9C%80%E7%BB%84%E6%88%90%E5%9B%BE%E7%89%87)
  - [参数](#%E5%8F%82%E6%95%B0-36)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-36)
  - [返回](#%E8%BF%94%E5%9B%9E-37)
- [前端---观看页-观看页面所需数据](#%E5%89%8D%E7%AB%AF---%E8%A7%82%E7%9C%8B%E9%A1%B5-%E8%A7%82%E7%9C%8B%E9%A1%B5%E9%9D%A2%E6%89%80%E9%9C%80%E6%95%B0%E6%8D%AE)
  - [参数](#%E5%8F%82%E6%95%B0-37)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-37)
  - [返回](#%E8%BF%94%E5%9B%9E-38)
- [前端--观看页-获取拉流地址](#%E5%89%8D%E7%AB%AF--%E8%A7%82%E7%9C%8B%E9%A1%B5-%E8%8E%B7%E5%8F%96%E6%8B%89%E6%B5%81%E5%9C%B0%E5%9D%80)
  - [参数](#%E5%8F%82%E6%95%B0-38)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-38)
  - [返回](#%E8%BF%94%E5%9B%9E-39)
- [系统后台首页-频道控制页面功能开关设置](#%E7%B3%BB%E7%BB%9F%E5%90%8E%E5%8F%B0%E9%A6%96%E9%A1%B5-%E9%A2%91%E9%81%93%E6%8E%A7%E5%88%B6%E9%A1%B5%E9%9D%A2%E5%8A%9F%E8%83%BD%E5%BC%80%E5%85%B3%E8%AE%BE%E7%BD%AE)
  - [参数](#%E5%8F%82%E6%95%B0-39)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-39)
  - [返回](#%E8%BF%94%E5%9B%9E-40)
- [频道装修权限--获取后台用户到频道装修权限](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE%E6%9D%83%E9%99%90--%E8%8E%B7%E5%8F%96%E5%90%8E%E5%8F%B0%E7%94%A8%E6%88%B7%E5%88%B0%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE%E6%9D%83%E9%99%90)
  - [参数](#%E5%8F%82%E6%95%B0-40)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-40)
  - [返回](#%E8%BF%94%E5%9B%9E-41)
- [频道装修-播放页logo。页脚数据获取](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE-%E6%92%AD%E6%94%BE%E9%A1%B5logo%E9%A1%B5%E8%84%9A%E6%95%B0%E6%8D%AE%E8%8E%B7%E5%8F%96)
  - [参数](#%E5%8F%82%E6%95%B0-41)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-41)
  - [返回](#%E8%BF%94%E5%9B%9E-42)
- [频道装修-播放页logo/页脚数据修改](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE-%E6%92%AD%E6%94%BE%E9%A1%B5logo%E9%A1%B5%E8%84%9A%E6%95%B0%E6%8D%AE%E4%BF%AE%E6%94%B9)
  - [参数](#%E5%8F%82%E6%95%B0-42)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-42)
  - [返回](#%E8%BF%94%E5%9B%9E-43)
- [频道装修-获取引导图信息](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE-%E8%8E%B7%E5%8F%96%E5%BC%95%E5%AF%BC%E5%9B%BE%E4%BF%A1%E6%81%AF)
  - [参数](#%E5%8F%82%E6%95%B0-43)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-43)
  - [返回](#%E8%BF%94%E5%9B%9E-44)
- [频道装修-引导图新建，或修改](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE-%E5%BC%95%E5%AF%BC%E5%9B%BE%E6%96%B0%E5%BB%BA%E6%88%96%E4%BF%AE%E6%94%B9)
  - [参数](#%E5%8F%82%E6%95%B0-44)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-44)
  - [返回](#%E8%BF%94%E5%9B%9E-45)
- [频道装修-直播剩余开始时间](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE-%E7%9B%B4%E6%92%AD%E5%89%A9%E4%BD%99%E5%BC%80%E5%A7%8B%E6%97%B6%E9%97%B4)
  - [参数](#%E5%8F%82%E6%95%B0-45)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-45)
  - [返回](#%E8%BF%94%E5%9B%9E-46)
- [频道装修-直播剩余开始时间 新建或者修改](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE-%E7%9B%B4%E6%92%AD%E5%89%A9%E4%BD%99%E5%BC%80%E5%A7%8B%E6%97%B6%E9%97%B4-%E6%96%B0%E5%BB%BA%E6%88%96%E8%80%85%E4%BF%AE%E6%94%B9)
  - [参数](#%E5%8F%82%E6%95%B0-46)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-46)
  - [返回](#%E8%BF%94%E5%9B%9E-47)
- [频道装修-观看人数统计显示](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE-%E8%A7%82%E7%9C%8B%E4%BA%BA%E6%95%B0%E7%BB%9F%E8%AE%A1%E6%98%BE%E7%A4%BA)
  - [参数](#%E5%8F%82%E6%95%B0-47)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-47)
  - [返回](#%E8%BF%94%E5%9B%9E-48)
- [频道装修-直播观看人数 新建或者修改](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE-%E7%9B%B4%E6%92%AD%E8%A7%82%E7%9C%8B%E4%BA%BA%E6%95%B0-%E6%96%B0%E5%BB%BA%E6%88%96%E8%80%85%E4%BF%AE%E6%94%B9)
  - [参数](#%E5%8F%82%E6%95%B0-48)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-48)
  - [返回](#%E8%BF%94%E5%9B%9E-49)
- [频道装修-封面图片获取](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE-%E5%B0%81%E9%9D%A2%E5%9B%BE%E7%89%87%E8%8E%B7%E5%8F%96)
  - [参数](#%E5%8F%82%E6%95%B0-49)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-49)
  - [返回](#%E8%BF%94%E5%9B%9E-50)
- [频道装修-封面图 新建或者修改](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE-%E5%B0%81%E9%9D%A2%E5%9B%BE-%E6%96%B0%E5%BB%BA%E6%88%96%E8%80%85%E4%BF%AE%E6%94%B9)
  - [参数](#%E5%8F%82%E6%95%B0-50)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-50)
  - [返回](#%E8%BF%94%E5%9B%9E-51)
- [频道装修-播放水印信息获取](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE-%E6%92%AD%E6%94%BE%E6%B0%B4%E5%8D%B0%E4%BF%A1%E6%81%AF%E8%8E%B7%E5%8F%96)
  - [参数](#%E5%8F%82%E6%95%B0-51)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-51)
  - [返回](#%E8%BF%94%E5%9B%9E-52)
- [频道装修-播放器水印 新建或者修改](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE-%E6%92%AD%E6%94%BE%E5%99%A8%E6%B0%B4%E5%8D%B0-%E6%96%B0%E5%BB%BA%E6%88%96%E8%80%85%E4%BF%AE%E6%94%B9)
  - [参数](#%E5%8F%82%E6%95%B0-52)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-52)
  - [返回](#%E8%BF%94%E5%9B%9E-53)
- [频道装修-微信公众号二维码信息](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE-%E5%BE%AE%E4%BF%A1%E5%85%AC%E4%BC%97%E5%8F%B7%E4%BA%8C%E7%BB%B4%E7%A0%81%E4%BF%A1%E6%81%AF)
  - [参数](#%E5%8F%82%E6%95%B0-53)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-53)
  - [返回](#%E8%BF%94%E5%9B%9E-54)
- [频道装修-微信公众号二维码 新建或者修改](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE-%E5%BE%AE%E4%BF%A1%E5%85%AC%E4%BC%97%E5%8F%B7%E4%BA%8C%E7%BB%B4%E7%A0%81-%E6%96%B0%E5%BB%BA%E6%88%96%E8%80%85%E4%BF%AE%E6%94%B9)
  - [参数](#%E5%8F%82%E6%95%B0-54)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-54)
  - [返回](#%E8%BF%94%E5%9B%9E-55)
- [频道装修-自定义菜单栏获取信息](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE-%E8%87%AA%E5%AE%9A%E4%B9%89%E8%8F%9C%E5%8D%95%E6%A0%8F%E8%8E%B7%E5%8F%96%E4%BF%A1%E6%81%AF)
  - [参数](#%E5%8F%82%E6%95%B0-55)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-55)
  - [返回](#%E8%BF%94%E5%9B%9E-56)
- [频道装修-自定义菜单新建](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE-%E8%87%AA%E5%AE%9A%E4%B9%89%E8%8F%9C%E5%8D%95%E6%96%B0%E5%BB%BA)
  - [参数](#%E5%8F%82%E6%95%B0-56)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-56)
  - [返回](#%E8%BF%94%E5%9B%9E-57)
- [频道装修-自定义菜单 修改](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE-%E8%87%AA%E5%AE%9A%E4%B9%89%E8%8F%9C%E5%8D%95-%E4%BF%AE%E6%94%B9)
  - [参数](#%E5%8F%82%E6%95%B0-57)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-57)
  - [返回](#%E8%BF%94%E5%9B%9E-58)
- [频道装修-自定义菜单 删除](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE-%E8%87%AA%E5%AE%9A%E4%B9%89%E8%8F%9C%E5%8D%95-%E5%88%A0%E9%99%A4)
  - [参数](#%E5%8F%82%E6%95%B0-58)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-58)
  - [返回](#%E8%BF%94%E5%9B%9E-59)
- [频道装修-自定义菜单 排序](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE-%E8%87%AA%E5%AE%9A%E4%B9%89%E8%8F%9C%E5%8D%95-%E6%8E%92%E5%BA%8F)
  - [参数](#%E5%8F%82%E6%95%B0-59)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-59)
  - [返回](#%E8%BF%94%E5%9B%9E-60)
- [频道装修-自定义广告获取频道广告设置](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE-%E8%87%AA%E5%AE%9A%E4%B9%89%E5%B9%BF%E5%91%8A%E8%8E%B7%E5%8F%96%E9%A2%91%E9%81%93%E5%B9%BF%E5%91%8A%E8%AE%BE%E7%BD%AE)
  - [参数](#%E5%8F%82%E6%95%B0-60)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-60)
  - [返回](#%E8%BF%94%E5%9B%9E-61)
- [频道装修-自定义广告-新建或者修改](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE-%E8%87%AA%E5%AE%9A%E4%B9%89%E5%B9%BF%E5%91%8A-%E6%96%B0%E5%BB%BA%E6%88%96%E8%80%85%E4%BF%AE%E6%94%B9)
  - [参数](#%E5%8F%82%E6%95%B0-61)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-61)
  - [返回](#%E8%BF%94%E5%9B%9E-62)
- [频道装修-自定义广告 删除](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE-%E8%87%AA%E5%AE%9A%E4%B9%89%E5%B9%BF%E5%91%8A-%E5%88%A0%E9%99%A4)
  - [参数](#%E5%8F%82%E6%95%B0-62)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-62)
  - [返回](#%E8%BF%94%E5%9B%9E-63)
- [频道装修--获取视频预告回放功能信息](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE--%E8%8E%B7%E5%8F%96%E8%A7%86%E9%A2%91%E9%A2%84%E5%91%8A%E5%9B%9E%E6%94%BE%E5%8A%9F%E8%83%BD%E4%BF%A1%E6%81%AF)
  - [参数](#%E5%8F%82%E6%95%B0-63)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-63)
  - [返回](#%E8%BF%94%E5%9B%9E-64)
- [频道装修--视频预告回放功能新建，或修改](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE--%E8%A7%86%E9%A2%91%E9%A2%84%E5%91%8A%E5%9B%9E%E6%94%BE%E5%8A%9F%E8%83%BD%E6%96%B0%E5%BB%BA%E6%88%96%E4%BF%AE%E6%94%B9)
  - [参数](#%E5%8F%82%E6%95%B0-64)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-64)
  - [返回](#%E8%BF%94%E5%9B%9E-65)
- [频道装修--问卷-题库创建题目](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE--%E9%97%AE%E5%8D%B7-%E9%A2%98%E5%BA%93%E5%88%9B%E5%BB%BA%E9%A2%98%E7%9B%AE)
  - [参数](#%E5%8F%82%E6%95%B0-65)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-65)
  - [返回](#%E8%BF%94%E5%9B%9E-66)
- [频道装修--问卷-问卷题目列表](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE--%E9%97%AE%E5%8D%B7-%E9%97%AE%E5%8D%B7%E9%A2%98%E7%9B%AE%E5%88%97%E8%A1%A8)
  - [参数](#%E5%8F%82%E6%95%B0-66)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-66)
  - [返回](#%E8%BF%94%E5%9B%9E-67)
- [频道装修--问卷-修改问卷题目](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE--%E9%97%AE%E5%8D%B7-%E4%BF%AE%E6%94%B9%E9%97%AE%E5%8D%B7%E9%A2%98%E7%9B%AE)
  - [参数](#%E5%8F%82%E6%95%B0-67)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-67)
  - [返回](#%E8%BF%94%E5%9B%9E-68)
- [频道装修--问卷-新建题目内容](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE--%E9%97%AE%E5%8D%B7-%E6%96%B0%E5%BB%BA%E9%A2%98%E7%9B%AE%E5%86%85%E5%AE%B9)
  - [参数](#%E5%8F%82%E6%95%B0-68)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-68)
  - [返回](#%E8%BF%94%E5%9B%9E-69)
- [频道装修--问卷-开启或者关闭问卷功能](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE--%E9%97%AE%E5%8D%B7-%E5%BC%80%E5%90%AF%E6%88%96%E8%80%85%E5%85%B3%E9%97%AD%E9%97%AE%E5%8D%B7%E5%8A%9F%E8%83%BD)
  - [参数](#%E5%8F%82%E6%95%B0-69)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-69)
  - [返回](#%E8%BF%94%E5%9B%9E-70)
- [频道装修--问卷-获取题目的具体内容](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE--%E9%97%AE%E5%8D%B7-%E8%8E%B7%E5%8F%96%E9%A2%98%E7%9B%AE%E7%9A%84%E5%85%B7%E4%BD%93%E5%86%85%E5%AE%B9)
  - [参数](#%E5%8F%82%E6%95%B0-70)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-70)
  - [返回](#%E8%BF%94%E5%9B%9E-71)
- [频道装修--问卷-提交答案](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE--%E9%97%AE%E5%8D%B7-%E6%8F%90%E4%BA%A4%E7%AD%94%E6%A1%88)
  - [参数](#%E5%8F%82%E6%95%B0-71)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-71)
  - [返回](#%E8%BF%94%E5%9B%9E-72)
- [频道装修--问卷-报名发送验证码](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE--%E9%97%AE%E5%8D%B7-%E6%8A%A5%E5%90%8D%E5%8F%91%E9%80%81%E9%AA%8C%E8%AF%81%E7%A0%81)
  - [参数](#%E5%8F%82%E6%95%B0-72)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-72)
  - [返回](#%E8%BF%94%E5%9B%9E-73)
- [频道装修--问卷-获取消费记录](#%E9%A2%91%E9%81%93%E8%A3%85%E4%BF%AE--%E9%97%AE%E5%8D%B7-%E8%8E%B7%E5%8F%96%E6%B6%88%E8%B4%B9%E8%AE%B0%E5%BD%95)
  - [参数](#%E5%8F%82%E6%95%B0-73)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-73)
  - [返回](#%E8%BF%94%E5%9B%9E-74)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## 访问地址

线上： 

测试： [https://apitest1.youinsh.cn](https://apitest.youinsh.cn/)

OSS上传路径定义，
关于用户类图片或者文件上传，如
```
用户上传相关  staging/user/{{user_id}}/images/{{uid}}/xxx.jpg
```
其中user_id为用户的user_id 
图片或者文件的名称为防止重复覆盖每次上传后为文件命名为：时间戳+原文件名  如1565943660文件名.jpg

关于企业频道的一些素材上传，如频道图片视频等，
上传地址为
```
企业相关    staging/enterprise/{{enterprise_id}}/{{类型}}/{{video_id}}/images/{{uid}}/xxx.jpg
```
其中enterprise_id为企业的id
类型：当存储的图片，二维码或者其他与分享某个视频或者企业有关则建议类型定为share
如：分享企业id为1000，频道id为2000，的图片
staging/enterprise/1000/share/video_2000/82abd4e4b50711e98ef5881fa100a65e/xxx.jpg

如上传企业id为1000，频道id为2000的文档
staging/enterprise/1000/doc/video_2000/pdf_file/82abd4e4b50711e98ef5881fa100a65e/xxx.pdf

如上传某个mp4到媒体库
staging/enterprise/1000/video/video_upload/82abd4e4b50711e98ef5881fa100a65e/xxx.mp4

```
固定为  staging/{{enterprise或者user}}/{{enterprise_id或者user_id}}/{{类型，可以是doc或者images或者share或者video，命名可以自定义}}/{{uid系统随机产生都一个随机都uid}}/文件名
```


错误码
```
400:统一未知错误
10100:用户名密码不匹配
10101:此用户无权登陆企业后台
10102:此用户无权
10103:账户已过期
10104:手机端无权登陆后台
10105:没有操作的权限（通常是功能性）
10106:验证码错误
10107:参数错误
10108:该用户已经存在
10109:该用户不存在
10110:发送验证码失败
```



## 系统--百度富文本所需参数接口
```
GET /api/v2/base/ueEditorController/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json

GET /api/v2/base/ueEditorController/

Content-Type: application/json
```

### 返回

```json
可从接口获取
```


## 手机获取验证码
```
POST /api/v2/base/get_verification_code/
```
### 参数
|名称|类型|是否必须|描述|
|----|----|----|----|
|`phone`|`str`|是|手机号码|
|`operate`|`str`|是|类型 1,2,3,4,5|
```
CODE_REGISTRATION = '1'注册
CODE_LOGIN = '2'    登陆
CODE_BIND = '3'     绑定
CODE_RESET_PASSWORD = '4'   重设密码
CODE_RESET_PHONE = '5'      重设手机
```
#### 请求示例

```json
POST /api/v2/base/get_verification_code/
Content-Type: application/json
{
    "phone": "xxx",
    "passwooperaterd": "xxx",
}
Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回

```json
{
    "msg": "success",
    "code": 200,
    "result": {}
}
```


## 用户自主注册企业后台账户
```
POST /api/v2/user/system/register/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|`tel`|`str`|是|手机号码|
|`name`|`str`|是|企业名称|
|`code`|`str`|是|验证码|
|`contacts`|`str`|是|企业简介|

#### 请求示例
```json
POST /api/v2/user/system/register/

Content-Type: application/json
{
    "tel": "xxx",
    "name": "xxx",
    "code": "xxx",
    "contacts": "xxx",
}
```
### 返回
```json
{
    "code": 200,
    "result": {},
    "msg": "短信已发送到手机,用户已经注册，密码还未修改"
}
```


## 企业用户后台登陆
```
POST /api/v2/user/system/login/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|`username`|`str`|是|用户名|
|`password`|`str`|是|密码|

#### 请求示例
```json
POST /api/v2/user/system/login/

Content-Type: application/json
{
    "username": "xxx",
    "password": "xxx",
}

```

### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {
        "login_role": "admin_role", //登陆用户的身份，讲师：teacher_role，管理员：admin_role，企业：enterprise_role
        "enterprise_logo": "xxx",       //企业logo地址
        "jwt_token": "xxx",             //token
        "exprise_time": 1565690300,     //token过期时间
        "flag": "flase"                 //是否是第一次登陆
    }
}
```


## 前台用户手机注册
```
POST /api/v2/user/phone/register/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|name|`str`|是|昵称|
|phone|`str`|是|手机号码|
|password|`str`|是|密码|
|code|`str`|是|验证码|
|enterprise_id|`str`|是|企业id|


#### 请求示例
```json
POST /api/v2/user/phone/register/

Content-Type: application/json
{
    "name": "xxx",
    "phone": "xxx",
    "password":"xxx",
    "code":"xx",
    "enterprise_id":"xx"
}

```
### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {
        "jwt_token": "xxx",             //token
        "exprise_time": 1565690300,     //token过期时间
    }
}
```



## 检测邮箱是否已经注册
```
PUT /api/v2/user/mail/register/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|email|`str`|是|昵称|



#### 请求示例
```json
PUT /api/v2/user/phone/register/

Content-Type: application/json
{
    "email": "xxx"
}
```
### 返回
```json
{
    "code": 200,
    "result": {},
    "msg": "success"
}
```

## 前台用户邮箱注册
```
POST /api/v2/user/mail/register/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|email|`str`|是|邮箱地址|
|password|`str`|是|密码|
|confirmPassword|`str`|是|重复密码|
|name|`str`|是|昵称|
|enterprise_id|`str`|是|企业id|


#### 请求示例
```json
POST /api/v2/user/mail/register/

Content-Type: application/json
{
    "email": "xxx",
    "password": "xxx",
    "confirmPassword":"xxx",
    "name":"xx",
    "enterprise_id":"xx"
}

```
### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {
        "jwt_token": "xxx",             //token
        "exprise_time": 1565690300,     //token过期时间
    }
}
```



## 前台用户手机登陆
```
POST /api/v2/user/phone/login/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|phone|`str`|是|手机号码|
|code|`str`|是|验证码|

#### 请求示例
```json
POST /api/v2/user/phone/login/

Content-Type: application/json
{
    "phone": "xxx",
    "code": "xxx"
}

```
### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {
        "jwt_token": "xxx",             //token
        "exprise_time": 1565690300,     //token过期时间
    }
}
```


## 前台用户用户名密码登陆
```
POST /api/v2/user/username/login/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|username|`str`|是|用户名|
|password|`str`|是|密码|

#### 请求示例
```json
POST /api/v2/user/username/login/

Content-Type: application/json
{
    "username": "xxx",
    "password": "xxx"
}

```
### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {
        "jwt_token": "xxx",             //token
        "exprise_time": 1565690300,     //token过期时间
    }
}
```


## 根据用户token获取用户信息
```
GET /api/v2/user/user_info/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json

GET /api/v2/user/user_info/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回

```json
{
    "result": {
        "id": 9,                            //用户user的id
        "username": "zjtest1.@youinsh.cn",  //用户名
        "email": "",                        //邮箱
        "owner": {                          //用户基本资料
            "user_id": "ca445c3ab8f211e982dd00163e08939d",//user_info唯一标识
            "name": "zjtest1mail",  //昵称
            "sex": 1,               //性别0：女  1:男
            "age": 30,              //年龄
            "tel": "",              //手机号码
            "image": "https://newtestcdn.youinsh.cn/staging/static/system/images/user/user-default.png",        //头像
            "description": null,            //个人签名
            "resume": null,                 //讲师简介
            "ban": 1,                       //封禁状态 # 1-正常　２－禁言　３－封禁
            "enterprise": "3",              //注册来自哪个企业
            "owner_enterprise": null,       //此用户所有拥有的企业id
            "position": "",                   //职位
            "company": "",                  //公司
            "sell_type": "vip",             //推销类型
            "job_number": null              //员工工号
        },
        "groups": [],               //所属组
        "is_active": true,          //是否允许登陆
        "oauth": []                 //第三方登陆信息
    },
    "code": 200,
    "msg": "success"
}
```


## 用户--更改用户昵称和头像
```
POST /api/v2/user/edit_userinfo/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|name|`str`|否|昵称|
|image|`str`|否|头像地址|

#### 请求示例
```json
POST /api/v2/user/edit_userinfo/

Content-Type: application/json
{
    "name": "xxx",
    "image": "xxx"
}

```
### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {
        
    }
}
```

## 用户--修改密码
```
POST /api/v2/user/edit_password/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|old_pwd|`str`|是|旧密码|
|first_pwd|`str`|是|新密码|
|sec_pwd|`str`|是|新密码|

#### 请求示例
```json
POST /api/v2/user/edit_password/

Content-Type: application/json
{
    "old_pwd": "xxx",
    "first_pwd": "xxx",
    "sec_pwd": "xxx"
}

```
### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {   
    }
}
```



## 用户--企业--创建或者修改营业执照
```
POST /api/v2/enterprise/certification/edit/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|name|`str`|是|企业名称|
|email|`str`|是|企业email|
|adress|`str`|地址||
|bussiness_license|`str`|是|企业营业执照号|
|image|`str`|是|营业执照图片oss地址|

#### 请求示例
```json
POST /api/v2/enterprise/certification/edit/

说明：当创建新当企业营业执照，所有参数都必须带入，
    当修改营业执照信息，只需要带入修改得参数，或者全部带入也可
Content-Type: application/json
{
    "name": "张测试企业",
    "email": "jew@qq.com",
    "adress": "看完饥饿和氛围",
    "bussiness_license": "12efwef2",
    "image": "static/wefwe.jpg"
}

```
### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
        "id": 1,
        "enterprise": "2",
        "name": "张测试企业",//企业名称
        "email": "jew@qq.com",//邮箱
        "adress": "看完饥饿和氛围",//地址
        "bussiness_license": "12efwef2",//营业执照号
        "image": "static/wefwe.jpg",//图片oss路径地址
        "image_url": "https://newtestcdn.youinsh.cn/staging/static/wefwe.jpg",//图片完整地址
        "status": 2,//状态。1:认证完成，2:认证中，3:认证失败
        "create_time": "2019-10-30T16:59:39.887164"
    }
}
```

## 用户--企业-查看自己企业营业执照信息
```
GET /api/v2/enterprise/certification/info/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json

GET /api/v2/enterprise/certification/info/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回

```json
{
    "msg": "success",
    "result": {
        "id": 1,
        "enterprise": "2",
        "name": "张测试企业",
        "email": "jew@qq.com",
        "adress": "看完饥饿和氛围",
        "bussiness_license": "12efwef2",
        "image": "static/wefwe.jpg",
        "image_url": "https://newtestcdn.youinsh.cn/staging/static/wefwe.jpg",
        "status": 1,
        "create_time": "2019-10-30T16:59:39.887164"
    },
    "code": 200
}
```


## 创建频道
```
POST /api/v2/course/create/video_info/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|title|`str`|是|频道标题|
|video_image|`str`|是|封面图片地址|
|start_time|`str`|是|开始直播时间，可以为空字符串或者不带入此参数，如果有格式为%Y-%m-%d %H:%M|



#### 请求示例
```json
POST /api/v2/course/create/video_info/

Content-Type: application/json
{
    "title": "xxx",
    "video_image": "xxx",
    "start_time": "2019-02-09 12:12"
}

```
### 返回
```json
{
    "result": {
        "id": 40,       //新建成功的频道id
        "video_id": "113d220ebfd111e982dd00163e08939d",//频道唯一标识
        "title": "这是第2个",   //频道标题
        "video_image": "https://newtestcdn.youinsh.cn/staging/static/3.jpg",//频道封面
        "start_time": "2019-09-19T12:12:00",//开始时间
        "browse_real_count": 0//真实观看人数
    },
    "code": 200,
    "msg": "success"
}
```



## 频道--获取频道简单列表（名称和id）
```
GET /api/v2/course/video/video_shot_list/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|page|`int`|否|当前页|
|size|`int`|否|每页加载条数默认为10|

#### 请求示例

```json

GET /api/v2/course/video/video_shot_list/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "result": [
        {
            "id": 1,        //频道id
            "video_id":     "05605436-4525-44f6-b1d0-5eb30fc434c6",     //频道唯一标识
            "title": "这是第1个"    //频道名称
        },
        {
            "id": 2,
            "video_id": "1317e00f-9b45-46b4-941e-aa7864a84cac",
            "title": "这是第2个"
        },
        {
            "id": 3,
            "video_id": "31c3f654-4520-4b2a-8a04-e7558a9db1a2",
            "title": "这是第3个"
        },
        {
            "id": 4,
            "video_id": "1bcb6b05-85c6-40e7-85e2-7f6a92a4c9e0",
            "title": "这是第4个"
        }
    ],
    "msg": "success",
    "code": 200,
}
```


## 一键复制频道，get列出所有频道
```
GET /api/v2/course/copy/video_info/?page=1&size=xx
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|page|`int`|否|当前页|
|size|`int`|否|每页加载条数默认为10|

#### 请求示例

```json

GET /api/v2/course/copy/video_info/?page=1&size=10

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "count": 4, //总数据条数
    "next": null,//下一页地址
    "result": [
        {
            "id": 1,        //频道id
            "video_id":     "05605436-4525-44f6-b1d0-5eb30fc434c6",     //频道唯一标识
            "title": "这是第1个"    //频道名称
        },
        {
            "id": 2,
            "video_id": "1317e00f-9b45-46b4-941e-aa7864a84cac",
            "title": "这是第2个"
        },
        {
            "id": 3,
            "video_id": "31c3f654-4520-4b2a-8a04-e7558a9db1a2",
            "title": "这是第3个"
        },
        {
            "id": 4,
            "video_id": "1bcb6b05-85c6-40e7-85e2-7f6a92a4c9e0",
            "title": "这是第4个"
        }
    ],
    "msg": "success",
    "code": 200,
    "previous": null        //上一页地址
}
```


## 复制频道
```
POST /api/v2/course/copy/video_info/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|video_id|`str`|是|频道id，对应get接口中返回的id|
|content|`list`|是|复制到对象.基础设置：basic，自定义菜单：custommenu，广告：adv|


#### 请求示例
```json
POST /api/v2/course/copy/video_info/

Content-Type: application/json
{
    "video_id": "xxx",
    "content":["basic","custommenu","adv"]
}

```
### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
        "video_id": 5   //新建的频道id
    }
}
```


## 后台首页频道列表
```
GET /api/v2/course/system/list/video_info/?q=搜索关键字&sort=默认排序&page=1&size=10
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|q|`str`|否|搜索的关键字|
|sort|`str`|否|默认排序|
|page|`int`|否|当前页|
|size|`int`|否|每页包含数据|

#### 请求示例

```json
GET /api/v2/search/system/video/?q={{q}}&sort=默认排序&page={{x}}&size={{10}}

q为搜索关键字可以为空，sort排序规则，默认排序，累计观看时长，累计观看人次，直播开始时间，直播结束时间

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "code": 200,
    "next": "http://127.0.0.1:8000/api/v2/course/system/list/video_info/?page=2&size=2",
    "msg": "success",
    "previous": null,
    "result": [
        {
            "id": 6,        //频道id
            "video_id": "07b9082a-8d59-4513-b810-488c1083eb88",     //频道唯一标识
            "title": "测试第2个",   //标题
            "video_image": "https://newtestcdn.youinsh.cn/staging/static/3.jpg",//封面图片
            "channel_icon":"http://sss.png",//频道图标
            "start_time":"2019-08-08T12:12:00",  //开始时间
            "browse_real_count": 10, //总观看人数
            "video_status": "直播还未开始",
            "active":1          //频道状态1:开启，2:关闭，3:删除
        },
        {
            "id": 5,
            "video_id": "e74181a9-0d9a-41b3-be36-a099f41c2d9a",
            "title": "这是第3个",
            "video_image": "https://newtestcdn.youinsh.cn/staging/static/3.jpg",
            "channel_icon":"http://sss.png",//频道图标
            "start_time": null,
            "browse_real_count": 10,
            "video_status": "直播还未开始",
            "active":1          //频道状态1:开启，2:关闭，3:删除
        }
    ],
    "count": 6
}
```


## 后台首页左侧账户信息
```
GET /api/v2/analysis/information/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json

GET /api/v2/analysis/information/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
        "total_spaces": 100,//总空间大小/G
        "total_amount": 0,//消费总金额
        "surplus_flow": 10,//剩余流量/G
        "total__flow": 10,//总流量/G
        "use_flow": 0,//已经使用的流量/G
        "use_spaces": 0,//已经使用的空间/G
        "version_name": "标准试用版",//版本名称
        "surplus_time": 495.86,//剩余时长/分钟
        "use_time": 4.14,//使用时长/分钟
        "expire_time": "2020-05-30T05:38:00Z",//过期时间
        "total_time": 500,//总时长/分钟
        "all_income": 0,//总消费金额
        "account": "0.00",//总余额
        "surplus_date": 204,//剩余天数
        "surplus_spaces": 100//剩余空间
    }
}

```


## 后台-首页-左侧数据概况
```
GET /api/v2/analysis/introduced/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json

GET /api/v2/analysis/introduced/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {
        "videos_count": 10,//已建频道数
        "live_count": 0,//视频文件数
        "medias_count": 3,//累计直播次数
        "watch_count": 0,//累计观看次数
        "recently_data": [//最近5场直播观看人次表
            0,
            0,
            0,
            0,
            0
        ]
    }
}

```



## 后台--获取推流密钥
```
POST /api/v2/course/channel/get_stream_url/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|video_id|`str`|是|频道id，对应get接口中返回的id|
|channel_type|`str`|是|推流类型，obs,web,meeting|



#### 请求示例
```json
POST /api/v2/course/channel/get_stream_url/

Content-Type: application/json
{
    "video_id":"3",
    "channel_type":"obs"
}
```
### 返回
```json
{
    "result": {
        "pull_data": {
            "url_rtmp": "rtmp://test1pull.youinsh.cn/enterprise3third/15656042105242765enterprise3third?auth_key=1565622254-0-0-b698204c57897f0c50f4b4b83465512d",//rtmp播放地址
            "url_hls": "https://test1pull.youinsh.cn/enterprise3third/15656042105242765enterprise3third.m3u8?auth_key=1565622254-0-0-2cf67dcb6aba8daa9e52de7ca74e5556",//hls播放地址
            "url_flv": "https://test1pull.youinsh.cn/enterprise3third/15656042105242765enterprise3third.flv?auth_key=1565622254-0-0-6c6c657212a86fdd8bbc71b6a4cb0b0c"//flv播放地址
        },
        "push_data": {
            "push_secret": "15656042105242765enterprise3third?auth_key=1565622254-0-0-03dfa5c8c5fc443a0978cda879367e54",//推流密钥
            "app_name": "enterprise3third",//推流appname
            "push_domain": "rtmp://test1push.youinsh.cn/enterprise3third/", //推流密钥的host
            "publish_url": "rtmp://test1push.youinsh.cn/enterprise3third/15656042105242765enterprise3third?auth_key=1565622254-0-0-03dfa5c8c5fc443a0978cda879367e54",//完整推流地址
            "cdn_domain": "test1push.youinsh.cn",//推流的host
            "stream_name": "15656042105242765enterprise3third"//流名
        }
    },
    "msg": "success",
    "code": 200
}
```


## 生成二维码
```
POST /api/v2/base/make/qrcode/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|url|`str`|是|需要生成二维码的url地址|
|questionnaire_file|`str`|否|oss路径|

#### 请求示例
```json
POST /api/v2/base/make/qrcode/

Content-Type: application/json
{
    "url":"https://efef",
    "questionnaire_file":"xxx"
}
```
### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {
        "url": "https://newtestcdn.youinsh.cnstaging/questionnaire_qrcode/e609bb9074c7295964f2a2117a18d02a.png" //二维码地址
    }
}
```

## 后台首页频道详情
```
GET /api/v2/course/system/detail/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`int`|是|频道id|
#### 请求示例

```json
GET /api/v2/course/system/detail/{{id}}/
Content-Type: application/json
Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```
### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
        "id": 2,        //频道id
        "video_id": "804e716a-8fd4-4233-82e2-a3f3c057fa4e",//频道video_id
        "title": "测试第2个",       //标题
        "video_image": "/wefewf/wefwef/wef.png",//封面图片
        "start_time": "2019-08-08T12:12:00",    //开始时间
        "show_chat": true,                      //是否显示聊天
        "chat_room_id": "5d521b1712215f0070ec4a92", //聊天室房间id
        "show_document": true,                  //是否显示文档
        "document_download": false,             //文档是否允许下载
        "document_turn": false,                 //文档是否允许翻页
        "show_index_watch": true,               //是否显示观看页
        "watch_url": "https://test1.youinsh.cn/live/watch/2/",//观看页地址
        "qrcode_url": "https://newtestcdn.youinsh.cn//staging/057dadb0-8205-423f-b4cd-765e2affda97/b5f00d2d8dbfcbd243229d3e095dfd91.png",//观看页二维码地址
        "video_status": {//频道推流状态
            "status": "live_over",
            "live_status": "直播已结束"
        }
    }
}
```


## 后台频道控制-设置频道参数
```
POST /api/v2/course/system/video_set/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`str`|是|频道id|
以下所有参数可选，设置哪个参数带入哪个不设置可以不用带
#### 请求示例
```json
POST /api/v2/course/system/video_set/{{id}}/

Content-Type: application/json

以下所有参数可选，设置哪个参数带入哪个不设置可以不用带
{
    "title": "修改标题",            //修改标题，
    "video_image": "static/3.jpg",//修改封面图oss路径
    "start_time":"2019-09-20 12:12",//开始时间
    "show_chat": 1,                 //是否显示聊天页面 1是，0否
    "show_document": 1,             //是否显示文档1，0
    "document_download": 1,         //文档是否允许下载1，0
    "document_turn": 0,             //文档是否允许翻页1，0
    "show_index_watch": 1,          //是否允许观看1，0
    "view_count_show": 1,            //是否显示观看人数1，0
    "active":1                      //1,开启频道，2:关闭频道，3:删除频道
}
```
### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {}
}
```


## 文档-上传文档后进行转换
```
POST /api/v2/course/doc/create_new_doc/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|video_id|`str`|是|频道id|
|files_name|`list`|是|文件名称|
|doc_url|`str`|是|文件oss路径|
|file_type|`str`|是|文件类型，后缀|

#### 请求示例
```json
POST /api/v2/course/doc/create_new_doc/

Content-Type: application/json
{
    "video_id":"2",
    "files_name":"融资路演1.pdf",
    "doc_url":"staging/doc/course/7ff289e2bcce11e9ba2b00163e0097a6vkrbv/pdf_file",
    "file_type":"pdf"
    }
```
### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {
        "doc_id": 3     //返回文档id
    }
}
```

## 文档-根据频道id获取频道的所有文档
```
GET /api/v2/course/doc/doc_file/{{id}}/?page=1&size=10
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`int`|是|频道id|
|page|`int`|否|当前页|
|size|`int`|否|每页显示条数，不带默认为10|

#### 请求示例

```json
GET /api/v2/course/doc/doc_file/{{id}}/?page=1&size=10

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "code": 200,
    "msg": "success",
    "previous": null,
    "count": 2,
    "next": null,
    "result": [
        {
            "id": 4,        //文档id
            "course": "12", //频道id
            "doc_name": "[\"21世纪商业评论 2018年第9期.pdf\"]",//文档名称
            "doc_converter_length": 94,     //文档页数
            "status": true,             //是否已经转换成功
            "type": "pdf",              //文档类型
            "create_time": "2019-08-13T13:49:37.095350",    //创建时间
            "last_page": 0,     //最后一次翻页所停留的页码
            "in_use": false,     //是否被使用
            "download_url": [
                "https://newtestcdn.youinsh.cn/staging/staging/doc/course/7ff289e2bcce11e9ba2b00163e0097a6vkrbv/pdf_file21世纪商业评论 2018年第9期.pdf"
            ]       //文档下载地址
        },
        {
            "id": 3,
            "course": "12",
            "doc_name": "[\"融资路演1.pdf\"]",
            "doc_converter_length": 20,
            "status": true,
            "type": "pdf",
            "create_time": "2019-08-13T13:44:42.028687",
            "last_page": 0,
            "in_use": false
        }
    ]
}
```


## 文档-删除文档
```
POST /api/v2/course/doc/del_file/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`int`|是|文档id|
|active|`int`|否|1：显示，0:删除|

#### 请求示例
```json
POST /api/v2/course/doc/del_file/{{id}}/

可以不带入参数active，不带参数默认为删除
Content-Type: application/json
{
    "active":0
}
```
### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {}
}
```

## 文档-设置文档为当前频道使用
```
POST /api/v2/course/doc/set_doc_index/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|doc_id|`str`|是|文档id|

#### 请求示例
```json
POST /api/v2/course/doc/set_doc_index/

Content-Type: application/json
{
    "doc_id":"2"
}
```
### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {}
}
```

## 文档-设置文档当前所在页码
```
POST /api/v2/course/doc/set_doc_page/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|doc_id|`str`|是|文档id|
|index_page|`str`|是|页数|

#### 请求示例
```json
POST /api/v2/course/doc/set_doc_page/

Content-Type: application/json
{
    "doc_id":"2",
    "index_page":"14"
}
```
### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {}
}
```

## 文档-根据文档id获取文档详细信息
```
GET /api/v2/course/doc/doc_detail/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`int`|是|频道id|

#### 请求示例

```json
GET /api/v2/course/doc/doc_detail/{{id}}/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {
        "id": 3,        //文档id
        "course": "11",//所属频道id
        "doc_path": "staging/doc/course/7ff289e2bcce11e9ba2b00163e0097a6vkrbv/pdf_file",//文档oss路径
        "doc_name": "[\"融资路演1.pdf\"]",//文档名
        "doc_converter_length": 20,//文档页数
        "status": true,     //是否已经转换
        "type": "pdf",      //文档类型
        "create_time": "2019-08-13T13:44:42.028687",//创建时间
        "image_path": [
            "https://newtestcdn.youinsh.cn/staging/doc/course/7ff289e2bcce11e9ba2b00163e0097a6vkrbv/pdf_file/pdf_image/1.png",
            "https://newtestcdn.youinsh.cn/staging/doc/course/7ff289e2bcce11e9ba2b00163e0097a6vkrbv/pdf_file/pdf_image/2.png"
        ],//文档转换为图片后所有地址
        "incomplete_url": [
            "staging/doc/course/7ff289e2bcce11e9ba2b00163e0097a6vkrbv/pdf_file/pdf_image/1.png",
            "staging/doc/course/7ff289e2bcce11e9ba2b00163e0097a6vkrbv/pdf_file/pdf_image/2.png"
        ],  //文档转换成图片后oss路径地址
        "last_page": 12,//当前文档最后停留页码
        "in_use": true,      //此文档是否设为频道演示文档
        "down_path":["https://cecece"]//文档下载地址
    }
}
```

## 统计-查看观看量
```
GET /api/v2/analysis/watch/pre_statistics/{{id}}/?pre_type=video
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`int`|是|频道id|
|pre_type|`str`|是|固定为video|

#### 请求示例

```json
GET /api/v2/analysis/watch/pre_statistics/{{id}}/?pre_type=video

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "msg": "success",
    "result": {
        "real_count": 3,        //真实浏览量
        "bogus_count": 43,      //虚假浏览量
        "show_real": true       //是否显示真实浏览量
    },
    "code": 200
}
```


## 统计-增加浏览量
```
POST /api/v2/analysis/watch/pre_statistics/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|pre_type|`str`|是|固定为video|

#### 请求示例
```json
POST /api/v2/analysis/watch/pre_statistics/{{id}}/

Content-Type: application/json
{
    "pre_type":"video"
}
```
### 返回
```json
{
    "msg": "success",
    "result": {
        "real_count": 3,        //真实浏览量
        "bogus_count": 43,      //虚假浏览量
        "show_real": true       //是否显示真实浏览量
    },
    "code": 200
}
```



## 统计-点赞数量
```
GET /api/v2/analysis/support/pre_statistics/{{id}}/?pre_type=video
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`int`|是|频道id|
|pre_type|`str`|是|固定为video|

#### 请求示例

```json
GET /api/v2/analysis/support/pre_statistics/{{id}}/?pre_type=video

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
        "real_count": 2,        //真实点赞数
        "bogus_count": 10,      //虚假点赞数
        "show_real": true          //是否显示真实数据
    }
}
```


## 统计-增加点赞次数
```
POST /api/v2/analysis/support/pre_statistics/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|pre_type|`str`|是|固定为video|

#### 请求示例
```json
POST /api/v2/analysis/support/pre_statistics/{{id}}/

Content-Type: application/json
{
    "pre_type":"video"
}
```
### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
        "real_count": 2,        //真实点赞数
        "bogus_count": 10,      //虚假点赞数
        "show_real": true          //是否显示真实数据
    }
}
```
## 统计分享---添加通过分享进入的用户记录
```
POST /api/v2/analysis/share/share_in/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|share_user_id|`int`|是|分享的用户id|
|course_id|`int`|是|频道id|
|enterprise_id|`int`|否|企业id|

#### 请求示例
```json
POST /api/v2/analysis/share/share_in/
Content-Type: application/json
{
    "share_user_id":1,
    "course_id":1

}
```
### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
    }
}


## 分享-web页面分享生成图片
```
POST /api/v2/course/share/web_poster/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|video_id|`str`|是|频道id|

#### 请求示例
```json
POST /api/v2/course/share/web_poster/

Content-Type: application/json
{
    "video_id":"2"
}
```
### 返回
```json
{
    "msg": "success",
    "result": {
        "poster_url": "https://newtestcdn.youinsh.cn/staging/video/6/poster/6_156577081271249.jpg"  // 分享到图片地址
    },
    "code": 200
}
```


## 分享-首页页面分享生成图片参数，前端需组成图片
```
POST /api/v2/course/share/mobile_poster/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|video_id|`str`|是|频道id|
|url|`str`|否|生成二维码到地址，如不传可为空默认为当前频道观看地址|

#### 请求示例
```json
POST /api/v2/course/share/mobile_poster/

Content-Type: application/json
{
    "video_id":"2"
}
```
### 返回
```json
返回数据可以是调用接口查看
```



## 前端---观看页-观看页面所需数据
```
GET /api/v2/decoration/control/main/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`int`|是|频道id|

#### 请求示例

```json
GET /api/v2/decoration/control/main/{{id}}/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "result": {
        "id": 12,       //频道id
        "video_id": "43db5ce6bf3e11e9ae17881fa100a65e",//频道唯一标识
        "title": "这是第1个",//频道标题
        "user": "6",//创建者id
        "enterprise": "2",//创建企业id
        "video_image": "static/3.jpg",//封面图地址
        "money": "0.00",//价格
        "chat_room_id": "5d55248417b54d0065727393",//聊天房间id
        "show_chat": true,//是否显示聊天页面
        "show_document": false,//是否显示文档，若为true则调用获取文档接口获取文档信息
        "document_download": false,             //文档是否允许下载
        "document_turn": false,                 //文档是否允许翻页
        "show_index_watch": true,//是否可以让用户观看
        "view_count_show": true,//是否显示观看量数据
        "active": 2,            //此频道状态1:开启，2:关闭，3:删除
        "themesettings": {  //主题内容
            "video_logo": "static/logo/enterprise_logo.png",//企业logo地址
            "watch_background_image": "static/logo/background.png",//观看页背景图地址
            "footer_info": null//观看页页脚文字
        },
        "prewatch": {//观看量数据
            "real_count": 0,//实际观看量
            "bogus_count": 0,//虚拟观看量
            "show_real": true//是否显示实际观看量。为true则取real_count否则取bogus_count
        },
        "guideimagesettings": {//引导图设置
            "guide_show": true,//是否显示引导图（进入观看页是否有5秒的广告）
            "guide_image": "static/3.jpg"//图片地址
        },
        "countdownsettings": {//直播倒计时内容
            "countdown_show": true,//是否显示
            "countdown_position": "top",//显示位置top：顶部，all：全屏
            "countdown_text": "距直播开始",//显示在时间前面的内容
            "start_time": "2019-09-09T12:12:00"//开始时间，自动换算还剩多久
        },
        "watermarksettings": {//播放器水印内容
            "watermark_show": true,//是否显示水印
            "watermark_position": "topleft",//水印位置topleft：左上，topright：又上，lowerleft：左下，lowerright：右下
            "water_url":"static/4.jpg"//水印地址
        },
        "wechatqrcode": {//微信公众号二维码内容
            "qrcode_show": true,//是否显示
            "pubilc_name": "有因测试",//公众号名称
            "qrcode_url": "static/3.jpg",//公众号二维码
            "enter_show": true//是否进入时弹出
        },
        "custommenu": [
            {
                "id": 1,        //id
                "menu_name": "聊天互动",//tab名称
                "menu_type": "chat",//类型
                "content_type": null,//内容类型
                "association": null,//关联视频的id list
                "content": "",//文本内容
                "sort": 0,//排序
                "video_list": {}//关联视频时，视频内容
            },
            {
                "id": 2,
                "menu_name": "直播简介",
                "menu_type": "text",
                "content_type": null,
                "association": null,
                "content": "为了房间可怜我发了晚饭\n微风你了我女人\nweww",
                "sort": 0,
                "video_list": {}
            },
            {
                "id": 6,
                "menu_name": "视频",
                "menu_type": "video",
                "content_type": "video",
                "association": "[1,2]",
                "content": "",
                "sort": 2,
                "video_list": [
                    {
                        "title": "1",
                        "url": "https://newtestcdn.youinsh.cn/staging/1",
                        "image": "https://newtestcdn.youinsh.cn/staging/1"
                    },
                    {
                        "title": "1",
                        "url": "https://newtestcdn.youinsh.cn/staging/1",
                        "image": "https://newtestcdn.youinsh.cn/staging/1"
                    }
                ]
            }
        ],
        "advsettings": [//自定义广告信息
            {
                "id": 53,//广告id
                "adv_type": "mobile",//广告分类
                "adv_position": "top",//广告未知
                "show_type": "text",//广告显示类型
                "adv_name": "手机顶部广告1",//广告名称
                "adv_image": "",//图片地址
                "hyperlink_url": "https://baidu.com",//超链接地址
                "sort": 0,//排序
                "create_time": "2019-10-17T16:40:28.194499"
            },
            {
                "id": 54,
                "adv_type": "mobile",
                "adv_position": "center",
                "show_type": "text",
                "adv_name": "手机中部广告1",
                "adv_image": "",
                "hyperlink_url": "https://baidu.com",
                "sort": 1,
                "create_time": "2019-10-17T16:40:28.203371"
            }
        ]
    },
    "msg": "success",
    "code": 200
}
```


## 前端--观看页-获取拉流地址
```
POST /api/v2/course/channel/get_pull_url/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|video_id|`str`|是|频道id，对应get接口中返回的id|
|channel_type|`str`|是|推流类型，obs,web,meeting|



#### 请求示例
```json
POST /api/v2/course/channel/get_pull_url/

Content-Type: application/json
{
    "video_id":"3",
    "channel_type":"obs"
}
```
### 返回
```json
{
    "result": {
        "pull_data": {
            "url_rtmp": "rtmp://test1pull.youinsh.cn/enterprise3third/15656042105242765enterprise3third?auth_key=1565622254-0-0-b698204c57897f0c50f4b4b83465512d",//rtmp播放地址
            "url_hls": "https://test1pull.youinsh.cn/enterprise3third/15656042105242765enterprise3third.m3u8?auth_key=1565622254-0-0-2cf67dcb6aba8daa9e52de7ca74e5556",//hls播放地址
            "url_flv": "https://test1pull.youinsh.cn/enterprise3third/15656042105242765enterprise3third.flv?auth_key=1565622254-0-0-6c6c657212a86fdd8bbc71b6a4cb0b0c"//flv播放地址
        }
    },
    "msg": "success",
    "code": 200
}
```


## 系统后台首页-频道控制页面功能开关设置
```
POST /api/v2/course/system/video_set/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`str`|是|频道id|
|title|`str`|否|频道标题|
|video_image|`str`|否|封面图|
|show_chat|`int`|否|是否显示聊天|
|show_document|`int`|否|是否显示文档|
|document_download|`int`|否|是否可以下载文档|
|document_turn|`int`|否|是否可以翻页文档|
|show_index_watch|`int`|否|是否显示首页观看|
|view_count_show|`int`|否|是否显示观看人数|

```
id是url中参数，当前所需要设置到频道，必须带入
其他参数所需要修改到带入，无需修改到不需要带
```

#### 请求示例
```json
POST /api/v2/course/system/video_set/{{id}}/

Content-Type: application/json
{
    "title": "修改标题",//修改频道标题
    "video_image": "static/3.jpg",//频道直播封面图修改
    "show_chat": 1,     //是否显示互动聊天 0不显示，1显示
    "show_document": 1,//是否显示文档 0不显示，1显示
    "document_download": 1,//文档是否可以下载，0不可以，1可以
    "document_turn": 0, //是否允许文档翻页，0不允许，1允许
    "show_index_watch": 1,//是否可以主页观看 0不可以，1可以
    "view_count_show": 1//是否显示观看人数统计 0不显示，1显示
}
```
### 返回
```json
{
    "msg": "success",
    "result": {},
    "code": 200
}
```




## 频道装修权限--获取后台用户到频道装修权限
```
GET /api/v2/controller/videomenu/get_video_menu/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json
GET /api/v2/controller/videomenu/get_video_menu/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
        "video_menu": [
            {
                "id": 1,
                "name": "基础设置",//一级目录
                "function_type": "video_menu",//权限类型（无需使用）
                "function_option_type": "checkbox",//无需使用
                "options": [//二级目录
                    {
                        "id": 1,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 1,
                        "value": "TRUE",//是否有权限true有权限，false没有权限
                        "description": "观看页主题设置",//二级菜单介绍
                        "code": "",
                        "function_option_id": 1,
                        "name": "观看页主题设置",//二级菜单名称
                        "operation": "operable"
                    },
                    {
                        "id": 3,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 1,
                        "value": "TRUE",
                        "description": "直播引导图",
                        "code": "",
                        "function_option_id": 3,
                        "name": "直播引导图",
                        "operation": "operable"
                    },
                    {
                        "id": 5,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 1,
                        "value": "TRUE",
                        "description": "直播倒计时",
                        "code": "",
                        "function_option_id": 5,
                        "name": "直播倒计时",
                        "operation": "operable"
                    },
                    {
                        "id": 7,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 1,
                        "value": "TRUE",
                        "description": "观众人数显示",
                        "code": "",
                        "function_option_id": 7,
                        "name": "观众人数显示",
                        "operation": "operable"
                    },
                    {
                        "id": 8,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 1,
                        "value": "TRUE",
                        "description": "直播封面背景图片设置",
                        "code": "",
                        "function_option_id": 8,
                        "name": "直播封面图",
                        "operation": "operable"
                    },
                    {
                        "id": 9,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 1,
                        "value": "TRUE",
                        "description": "视频logo以及水印设置",
                        "code": "",
                        "function_option_id": 9,
                        "name": "视频logo及水印",
                        "operation": "operable"
                    },
                    {
                        "id": 10,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 1,
                        "value": "TRUE",
                        "description": "公众号设置",
                        "code": "",
                        "function_option_id": 10,
                        "name": "公众号设置",
                        "operation": "operable"
                    }
                ]
            },
            {
                "id": 2,
                "name": "自定义菜单",
                "function_type": "video_menu",
                "function_option_type": "checkbox",
                "options": [
                    {
                        "id": 11,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 2,
                        "value": "TRUE",
                        "description": "观看页自定义菜单设置",
                        "code": "",
                        "function_option_id": 11,
                        "name": "观看页自定义菜单",
                        "operation": "operable"
                    }
                ]
            },
            {
                "id": 3,
                "name": "自定义广告",
                "function_type": "video_menu",
                "function_option_type": "checkbox",
                "options": [
                    {
                        "id": 12,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 3,
                        "value": "TRUE",
                        "description": "自定义广告页面设置",
                        "code": "",
                        "function_option_id": 12,
                        "name": "页面配置",
                        "operation": "operable"
                    },
                    {
                        "id": 13,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 3,
                        "value": "TRUE",
                        "description": "自定义广告数据记录",
                        "code": "",
                        "function_option_id": 13,
                        "name": "数据记录",
                        "operation": "operable"
                    }
                ]
            },
            {
                "id": 4,
                "name": "多人协助",
                "function_type": "video_menu",
                "function_option_type": "checkbox",
                "options": [
                    {
                        "id": 14,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 4,
                        "value": "TRUE",
                        "description": "多人协作",
                        "code": "",
                        "function_option_id": 14,
                        "name": "多人协作",
                        "operation": "operable"
                    }
                ]
            },
            {
                "id": 5,
                "name": "报名问卷",
                "function_type": "video_menu",
                "function_option_type": "checkbox",
                "options": [
                    {
                        "id": 15,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 5,
                        "value": "TRUE",
                        "description": "报名问卷页面设置",
                        "code": "",
                        "function_option_id": 15,
                        "name": "页面配置",
                        "operation": "operable"
                    },
                    {
                        "id": 16,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 5,
                        "value": "TRUE",
                        "description": "报名问卷数据记录",
                        "code": "",
                        "function_option_id": 16,
                        "name": "数据记录",
                        "operation": "operable"
                    }
                ]
            },
            {
                "id": 6,
                "name": "互动打赏",
                "function_type": "video_menu",
                "function_option_type": "checkbox",
                "options": [
                    {
                        "id": 17,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 6,
                        "value": "TRUE",
                        "description": "互动打赏配置",
                        "code": "",
                        "function_option_id": 17,
                        "name": "打赏配置",
                        "operation": "operable"
                    },
                    {
                        "id": 18,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 6,
                        "value": "TRUE",
                        "description": "道具打赏记录",
                        "code": "",
                        "function_option_id": 18,
                        "name": "道具打赏记录",
                        "operation": "operable"
                    },
                    {
                        "id": 19,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 6,
                        "value": "TRUE",
                        "description": "现金打赏记录",
                        "code": "",
                        "function_option_id": 19,
                        "name": "现金打赏记录",
                        "operation": "operable"
                    }
                ]
            },
            {
                "id": 7,
                "name": "互动投票",
                "function_type": "video_menu",
                "function_option_type": "checkbox",
                "options": [
                    {
                        "id": 20,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 7,
                        "value": "TRUE",
                        "description": "互动投票设置",
                        "code": "",
                        "function_option_id": 20,
                        "name": "互动投票",
                        "operation": "operable"
                    }
                ]
            },
            {
                "id": 8,
                "name": "竞答红包",
                "function_type": "video_menu",
                "function_option_type": "checkbox",
                "options": [
                    {
                        "id": 21,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 8,
                        "value": "TRUE",
                        "description": "竞答红包题库设置",
                        "code": "",
                        "function_option_id": 21,
                        "name": "竞答红包题库",
                        "operation": "operable"
                    },
                    {
                        "id": 22,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 8,
                        "value": "TRUE",
                        "description": "竞答红包记录",
                        "code": "",
                        "function_option_id": 22,
                        "name": "竞答红包记录",
                        "operation": "operable"
                    }
                ]
            },
            {
                "id": 9,
                "name": "授权观看",
                "function_type": "video_menu",
                "function_option_type": "checkbox",
                "options": [
                    {
                        "id": 24,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 9,
                        "value": "TRUE",
                        "description": "授权观看设置授权类型",
                        "code": "",
                        "function_option_id": 24,
                        "name": "授权类型",
                        "operation": "operable"
                    },
                    {
                        "id": 25,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 9,
                        "value": "TRUE",
                        "description": "授权观看付费记录",
                        "code": "",
                        "function_option_id": 25,
                        "name": "付费记录",
                        "operation": "operable"
                    },
                    {
                        "id": 26,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 9,
                        "value": "TRUE",
                        "description": "授权观看手机登记记录表",
                        "code": "",
                        "function_option_id": 26,
                        "name": "手机登陆表",
                        "operation": "operable"
                    },
                    {
                        "id": 27,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 9,
                        "value": "TRUE",
                        "description": "授权观看手机白名单表",
                        "code": "",
                        "function_option_id": 27,
                        "name": "手机白名单",
                        "operation": "operable"
                    },
                    {
                        "id": 28,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 9,
                        "value": "TRUE",
                        "description": "授权观看用户白名单设置",
                        "code": "",
                        "function_option_id": 28,
                        "name": "用户白名单",
                        "operation": "operable"
                    }
                ]
            },
            {
                "id": 10,
                "name": "分享嵌入",
                "function_type": "video_menu",
                "function_option_type": "checkbox",
                "options": [
                    {
                        "id": 29,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 10,
                        "value": "TRUE",
                        "description": "分享嵌入邀请卡分享设置",
                        "code": "",
                        "function_option_id": 29,
                        "name": "邀请卡分享设置",
                        "operation": "operable"
                    },
                    {
                        "id": 30,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 10,
                        "value": "TRUE",
                        "description": "分享嵌入微信分享设置",
                        "code": "",
                        "function_option_id": 30,
                        "name": "微信分享设置",
                        "operation": "operable"
                    },
                    {
                        "id": 31,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 10,
                        "value": "TRUE",
                        "description": "分享嵌入微信嵌入设置",
                        "code": "",
                        "function_option_id": 31,
                        "name": "微信嵌入",
                        "operation": "operable"
                    },
                    {
                        "id": 32,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 10,
                        "value": "TRUE",
                        "description": "分享嵌入直播播放器嵌入代码",
                        "code": "",
                        "function_option_id": 32,
                        "name": "播放器嵌入",
                        "operation": "operable"
                    }
                ]
            },
            {
                "id": 11,
                "name": "视频预告回放",
                "function_type": "video_menu",
                "function_option_type": "checkbox",
                "options": [
                    {
                        "id": 33,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 11,
                        "value": "TRUE",
                        "description": "视频预告回放添加视频功能",
                        "code": "",
                        "function_option_id": 33,
                        "name": "添加视频",
                        "operation": "operable"
                    },
                    {
                        "id": 34,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 11,
                        "value": "TRUE",
                        "description": "视频预告回放回看编辑",
                        "code": "",
                        "function_option_id": 34,
                        "name": "回看编辑",
                        "operation": "operable"
                    }
                ]
            },
            {
                "id": 12,
                "name": "消费上限",
                "function_type": "video_menu",
                "function_option_type": "checkbox",
                "options": [
                    {
                        "id": 35,
                        "support_export": true,
                        "has_export": false,
                        "application": null,
                        "function_id": 12,
                        "value": "TRUE",
                        "description": "消费上限设置",
                        "code": "",
                        "function_option_id": 35,
                        "name": "消费上限",
                        "operation": "operable"
                    }
                ]
            }
        ]
    }
}
```



## 频道装修-播放页logo。页脚数据获取
```
GET /api/v2/decoration/theme/info/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`int`|是|频道id|

#### 请求示例

```json
GET /api/v2/decoration/theme/info/{{id}}/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
        "id": 1,    //主题设置表id
        "course": "10",//频道id
        "enterprise": "2",//企业id
        "video_logo": "static/test.jpg",//企业logo图片地址
        "watch_background_image": "static/bg.jpg",//观看页背景图地址
        "footer_info": "着是个页脚1111",//页脚信息
        "footer_image": "https://newtestcdn.youinsh.cn/staging/static/logo/foot_image.jpg",//页脚图片
        "create_time": "2019-08-15T16:01:30.956201"//创建时间
    }
}
```


## 频道装修-播放页logo/页脚数据修改
```
POST /api/v2/decoration/theme/edit/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|course|`str`|是|频道id|
|video_logo|`str`|否|频道logo|
|footer_info|`str`|否|页脚图片|
|footer_info|`str`|否|页脚说明|



#### 请求示例
```json
POST /api/v2/decoration/theme/edit/

Content-Type: application/json
{
	"course":"10",
    "video_logo": "static/test.jpg",
    "footer_info": "static/bg.jpg",
    "footer_info": "着是个页脚"
}
```
### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {
        "id": 1,
        "course": "10",
        "enterprise": "2",
        "video_logo": "static/test.jpg",
        "watch_background_image": "static/bg.jpg",
        "footer_info": "着是个页脚",
        "footer_image": "https://newtestcdn.youinsh.cn/staging/static/logo/foot_image.jpg",
        "create_time": "2019-08-15T16:01:30.956201"
    }
}
```

## 频道装修-获取引导图信息
```
GET /api/v2/decoration/guideimage/info/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`int`|是|频道id|

#### 请求示例

```json
GET /api/v2/decoration/guideimage/info/{{id}}/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {
        "id": 5,
        "course": "10",//频道id
        "enterprise": "2",//企业id
        "guide_show": false,//是否显示
        "guide_image": "static/h1111gu.jpg",//引导图地址
        "create_time": "2019-08-20T16:46:28.350109"
    }
}
```


## 频道装修-引导图新建，或修改
```
POST /api/v2/decoration/guideimage/edit/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|course|`str`|是|频道id|
|guide_show|`str`|否|是否显示|
|guide_image|`str`|否|观看页背景图|
```
如若为新建，则3个参数都必须有，
如为修改，则带入修改都字段
```

#### 请求示例
```json
POST /api/v2/decoration/guideimage/edit/

Content-Type: application/json
{
    "course": "10",
    "guide_show": 1,
    "guide_image":"jwhef.jpg"
}
```
### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {
        "id": 5,
        "course": "10",//频道id
        "enterprise": "2",//企业id
        "guide_show": false,//是否显示
        "guide_image": "static/h1111gu.jpg",//引导图地址
        "create_time": "2019-08-20T16:46:28.350109"
    }
}
```


## 频道装修-直播剩余开始时间
```
GET /api/v2/decoration/countdown/info/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`int`|是|频道id|

#### 请求示例

```json
GET /api/v2/decoration/countdown/info/{{id}}/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {
        "id": 3,
        "course": "10", //频道id
        "enterprise": "2",//企业id
        "countdown_show": true,//是否显示剩余时间
        "countdown_position": "top",//显示位置top:顶部，all:全屏
        "countdown_text": "还剩下",//显示自定义文字
        "start_time": "2019-09-20T12:12:00",//开始时间
        "create_time": "2019-08-20T17:34:41.115401"
    }
}
```


## 频道装修-直播剩余开始时间 新建或者修改
```
POST /api/v2/decoration/countdown/edit/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|course|`str`|是|频道id|
|countdown_show|`str`|否|是否显示|
|start_time|`str`|否|开始时间 格式：2019-12-12 12:12|
|countdown_position|`str`|否|显示位置|
|countdown_text|`str`|否|显示的自定义文字|
```
如若为新建，则所有参数都必须有，
如为修改，则带入修改都字段
```

#### 请求示例
```json
POST /api/v2/decoration/countdown/edit/

Content-Type: application/json
{
    "course": "10",
    "countdown_show": 1,
    "start_time": "2019-09-20 12:12",
    "countdown_position": "top",
    "countdown_text": "还剩下"
}
```
### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {
        "id": 3,
        "course": "10", //频道id
        "enterprise": "2",//企业id
        "countdown_show": true,//是否显示剩余时间
        "countdown_position": "top",//显示位置top:顶部，all:全屏
        "countdown_text": "还剩下",//显示自定义文字
        "start_time": "2019-09-20T12:12:00",//开始时间
        "create_time": "2019-08-20T17:34:41.115401"
    }
}
```



## 频道装修-观看人数统计显示
```
GET /api/v2/decoration/prewatch/info/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`int`|是|频道id|

#### 请求示例

```json
GET /api/v2/decoration/prewatch/info/{{id}}/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
        "id": 2,
        "enterprise": "2",  //企业id
        "course": "10",//频道id
        "type": "video",//统计类型video:频道
        "browse_real_count": 5,//真实观看人数
        "browse_dummy_count": 100,//初始显示的人数
        "browse_dummy_add": 10,//虚拟显示人数每次增长步长
        "concurrency_count": 0,//最大并发（弃用）
        "show_real": true,//是否显示真实人数
        "create_date": "2019-08-15"
    }
}
```


## 频道装修-直播观看人数 新建或者修改
```
POST /api/v2/decoration/countdown/edit/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|course|`str`|是|频道id|
|watch_type|`str`|否|固定为video|
|browse_dummy_count|`str`|否|虚拟显示初始量|
|browse_dummy_add|`str`|否|增加步长|
|show_real|`str`|否|是否显示真实数据|
```
如若为新建，则所有参数都必须有，
如为修改，则带入修改都字段
```

#### 请求示例
```json
POST /api/v2/decoration/countdown/edit/

Content-Type: application/json
{
    "course": "10",
    "watch_type": "video",
    "browse_dummy_count": "100",
    "browse_dummy_add": "10",
    "show_real": "1"
}
```
### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
        "id": 2,
        "enterprise": "2",  //企业id
        "course": "10",//频道id
        "type": "video",//统计类型video:频道
        "browse_real_count": 5,//真实观看人数
        "browse_dummy_count": 100,//初始显示的人数
        "browse_dummy_add": 10,//虚拟显示人数每次增长步长
        "concurrency_count": 0,//最大并发（弃用）
        "show_real": true,//是否显示真实人数
        "create_date": "2019-08-15"
    }
}
```


## 频道装修-封面图片获取
```
GET /api/v2/decoration/videoimage/info/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`int`|是|频道id|

#### 请求示例

```json
GET /api/v2/decoration/videoimage/info/{{id}}/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
        "video_image": "https://newtestcdn.youinsh.cn/staging/static/enterprsie/2/fwefewf.jpg",//图片地址
        "channel_icon":"https"//频道图标
    }
}
```


## 频道装修-封面图 新建或者修改
```
POST /api/v2/decoration/videoimage/edit/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|course|`str`|是|频道id|
|video_image|`str`|否|图片oss路径|
|channel_icon|`str`|否|图片oss路径|

```
如若为新建，则所有参数都必须有，
如为修改，则带入修改都字段
```

#### 请求示例
```json
POST /api/v2/decoration/videoimage/edit/

Content-Type: application/json
{
    "course": "10",
    "video_image": "static/enterprsie/2/dssdwdwd.jpg",
    "channel_icon":"ssss"
    
}
```
### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
        "video_image": "https://newtestcdn.youinsh.cn/staging/static/enterprsie/2/fwefewf.jpg",//图片地址
        "channel_icon":""
    }
}
```


## 频道装修-播放水印信息获取
```
GET /api/v2/decoration/watermark/info/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`int`|是|频道id|

#### 请求示例

```json
GET /api/v2/decoration/watermark/info/{{id}}/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "result": {
        "id": 2,
        "course": "10",
        "enterprise": "2",
        "watermark_show": false,//是否显示水印效果
        "watermark_position": "topleft",//位置  topleft：左上，topright：右上，lowerleft：左下，lowerright：右下
        "water_url": "static/jkwhfwe.jpg",//水印图片地址
        "create_time": "2019-08-21T09:58:19.817084"
    },
    "msg": "success",
    "code": 200
}
```


## 频道装修-播放器水印 新建或者修改
```
POST /api/v2/decoration/watermark/edit/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|course|`str`|是|频道id|
|watermark_show|`str`|否|是否显示 0:不显示，1显示|
|watermark_position|`str`|是|显示位置 topleft：左上，topright：右上，lowerleft：左下，lowerright：右下|
|water_url|`str`|否|图片oss路径|
```
如若为新建，则所有参数都必须有，
如为修改，则带入修改都字段
```

#### 请求示例
```json
POST /api/v2/decoration/watermark/edit/

Content-Type: application/json
{
    "course": "10",
    "watermark_show": 0,
    "watermark_position": "topleft",
    "water_url": "static/jkwhfwe.jpg"
}
```
### 返回
```json
{
    "result": {
        "id": 2,
        "course": "10",
        "enterprise": "2",
        "watermark_show": false,
        "watermark_position": "topright",
        "water_url": "static/jkwhfwe.jpg",
        "create_time": "2019-08-21T09:58:19.817084"
    },
    "msg": "success",
    "code": 200
}
```


## 频道装修-微信公众号二维码信息
```
GET /api/v2/decoration/wechatqrcode/info/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`int`|是|频道id|

#### 请求示例

```json
GET /api/v2/decoration/wechatqrcode/info/{{id}}/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "result": {
        "id": 2,
        "course": "10",
        "enterprise": "2",
        "qrcode_show": true,    //是否显示二维码
        "pubilc_name": "我的公众号",//显示的公众号名称
        "qrcode_url": "jhgfw/jhewf.jpg",//二维码图片
        "enter_show": false,//是否进入播放页面弹出弹框显示
        "create_time": "2019-08-21T10:00:19.834352"
    },
    "msg": "success",
    "code": 200
}
```


## 频道装修-微信公众号二维码 新建或者修改
```
POST /api/v2/decoration/wechatqrcode/edit/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|course|`str`|是|频道id|
|qrcode_show|`str`|否|是否显示 0:不显示，1显示|
|pubilc_name|`str`|是|显示的公众号名称|
|qrcode_url|`str`|否|图片oss路径|
|enter_show|`str`|否|是否弹框显示 0:不弹框，1:弹框|
```
如若为新建，则所有参数都必须有，
如为修改，则带入修改都字段
```

#### 请求示例
```json
POST /api/v2/decoration/wechatqrcode/edit/

Content-Type: application/json
{
    "course": "10",
    "qrcode_show": 1,
    "pubilc_name": "我的公众号111",
    "qrcode_url": "jhgfw/qwwqwqwq.jpg",
    "enter_show": 0
}
```
### 返回
```json
{
    "result": {
        "id": 2,
        "course": "10",
        "enterprise": "2",
        "qrcode_show": true,    //是否显示二维码
        "pubilc_name": "我的公众号",//显示的公众号名称
        "qrcode_url": "jhgfw/jhewf.jpg",//二维码图片
        "enter_show": false,//是否进入播放页面弹出弹框显示
        "create_time": "2019-08-21T10:00:19.834352"
    },
    "msg": "success",
    "code": 200
}
```



## 频道装修-自定义菜单栏获取信息
```
GET /api/v2/decoration/custommenu/info/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`int`|是|频道id|

#### 请求示例

```json
GET /api/v2/decoration/custommenu/info/{{id}}/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": [
        {
            "id": 3,
            "menu_name": "聊天互动",//菜单显示名称
            "menu_type": "chat",//菜单类型（暂时只支持以下 text：图文，video：视频，chat：聊天互动，rank：榜单排行）
            "content_type": null,//当为video则会关联视频表，这个字段会有数据
            "association": null,//当关联了视频，这个代表视频表的id
            "content": "",//图文模式显示的内容
            "video_list": [//当关联视频，视频内容
                    {
                        "title": "1",
                        "url": "https://newtestcdn.youinsh.cn/staging/1",
                        "image": "https://newtestcdn.youinsh.cn/staging/1"
                    },
                    {
                        "title": "1",
                        "url": "https://newtestcdn.youinsh.cn/staging/1",
                        "image": "https://newtestcdn.youinsh.cn/staging/1"
                    }
                ]
        },
        {
            "id": 4,
            "menu_name": "我的",
            "menu_type": "text",
            "content_type": null,
            "association": null,
            "content": "qwqwqw",
            "video_list":[]
        },
        {
            "id": 5,
            "menu_name": "榜单",
            "menu_type": "rank",
            "content_type": null,
            "association": null,
            "content": "榜单暂未开发",
            "video_list":[]
        }
    ]
}
```


## 频道装修-自定义菜单新建
```
POST /api/v2/decoration/custommenu/add/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|course|`str`|是|频道id|
|menu_name|`str`|是|是否显示 0:不显示，1显示|
|menu_type|`str`|是|显示的公众号名称|
|content|`str`|是|图片oss路径|
|association|`str`|否|关联当视频id,传递参数为[1,2]|
```
如若为新建，则所有参数都必须有，
如为修改，则带入修改都字段
当关联视频menu_type=video，association参数使用list，里面存放视频当id，转换成str传递
如："[1,2,3]"

```

#### 请求示例
```json
POST /api/v2/decoration/custommenu/add/

Content-Type: application/json
{
    "course": "10",
    "menu_name": "介绍2222",
    "menu_type": "text",
    "content":"今晚和放开我。。",
    "association":"1"//当type为video关联视频，此字段必须，其他不需要带入
}
```
### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {
        "id": 7,
        "menu_name": "介绍2222",
        "menu_type": "text",
        "content_type": null,
        "association": null,
        "content": "今晚和放开我。。"
    }
}
```



## 频道装修-自定义菜单 修改
```
POST /api/v2/decoration/custommenu/edit/{{id}}
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`str`|是|获取到到自定义菜单的id|
|menu_name|`str`|是|是否显示 0:不显示，1显示|
|menu_type|`str`|是|显示的公众号名称|
|content|`str`|是|图片oss路径|


#### 请求示例
```json
POST /api/v2/decoration/custommenu/edit/{{id}}

Content-Type: application/json
{
    "menu_type": "text",
    "menu_name": "我的",
    "content": "qwqwqw"
}
```
### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {
        "id": 7,
        "course": "10",
        "enterprise": "2",
        "menu_name": "我的",
        "menu_type": "text",
        "content_type": null,
        "association": null,
        "content": "qwqwqw",
        "create_time": "2019-08-21T17:51:35.281687"
    }
}
```

## 频道装修-自定义菜单 删除
```
POST /api/v2/decoration/custommenu/del/{{id}}
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`str`|是|获取到到自定义菜单的id|

#### 请求示例
```json
POST /api/v2/decoration/custommenu/del/{{id}}

Content-Type: application/json

```
### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {}
}
```


## 频道装修-自定义菜单 排序
```
POST /api/v2/decoration/custommenu/sort/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`int`|是|获取到到自定义菜单的id|
|sort|`int`|是|排序值，正整形，越小越靠前|

#### 请求示例
```json
POST /api/v2/decoration/custommenu/sort/

Content-Type: application/json

```
### 返回
```json
[
    {
        "id": 3,//菜单id
        "sort": 1//菜单排序值，越小越靠前
    },
    {
        "id": 4,
        "sort": 3
    },
    {
        "id": 5,
        "sort": 2
    }
]
```



## 频道装修-自定义广告获取频道广告设置
```
GET /api/v2/decoration/advertisement/info/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`int`|是|频道id|

#### 请求示例

```json
GET /api/v2/decoration/advertisement/info/{{id}}/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "result": [
        {
            "id": 16,   //广告id
            "adv_type": "mobile",//广告显示端，mobilde:手机广告,pc:web广告
            "adv_position": "top",//广告位置，top：顶部，center：中部
            "show_type": "text",//广告类型，text：显示文字，image：显示图片
            "adv_name": "test3wwwww",//显示的文字内容
            "adv_image": null,//显示的图片地址
            "hyperlink_url": "https://baidu.com",//超链接店址
            "sort":1,//排序
            "create_time": "2019-08-26T11:36:15.287772"//新建时间
        },
        {
            "id": 17,
            "adv_type": "mobile",
            "adv_position": "top",
            "show_type": "text",
            "adv_name": "test4",
            "adv_image": null,
            "hyperlink_url": "https://baidu.com",
            "sort":2,//排序
            "create_time": "2019-08-26T11:36:15.289044"
        },
        {
            "id": 18,
            "adv_type": "mobile",
            "adv_position": "top",
            "show_type": "image",
            "adv_name": null,
            "adv_image": "https://newtestcdn.youinsh.cn/staging/static/kjwefjkew/kwjenf.jpg",
            "hyperlink_url": "https://baidu.com",
            "sort":3,//排序
            "create_time": "2019-08-26T11:36:15.290254"
        }
    ],
    "msg": "success",
    "code": 200
}
```


## 频道装修-自定义广告-新建或者修改
```
POST /api/v2/decoration/advertisement/update/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|course|`str`|是|频道id|
|adv_type|`str`|是|广告类型，手机：mobile，电脑：pc|
|adv_name|`str`|是|文字广告的文字内容|
|adv_image|`str`|是|图片广告的图片地址|
|adv_position|`str`|是|广告位置，top：顶部。center：中间|
|show_type|`str`|是|文字还是图片，text:文字，image:图片|
|hyperlink_url|`str`|是|超链接地址|
|sort|`str`|排序||
```
广告搜索出来当所有广告都应该带入参数。
旧的已经存在都广告都必须有id这个参数，
新建的广告不需要id
当前频道有多少个广告带入多少个字典
```

#### 请求示例
```json
POST /api/v2/decoration/advertisement/update/

Content-Type: application/json
[
    {
    	"id":16,// 广告id，有此参数此广告已经存在，作为修改
        "course": "10", //频道id
        "adv_type": "mobile",//广告是手机还是web，参数固定为mobile或者pc
        "adv_position": "top",//广告位置参数，top或者center
        "show_type": "text",//广告类型文字还是图片，text或者image
        "adv_name": "test3wwwww",//如果是文字，文字广告内容
        "adv_image":"xxx",//图片广告地址
        "hyperlink_url": "https://baidu.com",//图片广告图片oss地址
        "sort":1,//排序越小越靠前
    },
    {
        "course": "10", //频道id
        "adv_type": "mobile",//广告是手机还是web，参数固定为mobile或者pc
        "adv_position": "top",//广告位置参数，top或者center
        "show_type": "text",//广告类型文字还是图片，text或者image
        "adv_name": "test3wwwww",//如果是文字，文字广告内容
        "adv_image":"xxx",//图片广告地址
        "hyperlink_url": "https://baidu.com",//图片广告图片oss地址
        "sort":1,//排序越小越靠前
    }
    
]
```
### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {
    }
}
```




## 频道装修-自定义广告 删除
```
POST /api/v2/decoration/advertisement/del/{{id}}
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`str`|是|获取到到自定义广告的id|

#### 请求示例
```json
POST /api/v2/decoration/advertisement/del/{{id}}

Content-Type: application/json

```
### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {}
}
```

## 频道装修--获取视频预告回放功能信息
```
GET /api/v2/decoration/preview/info/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`int`|是|频道id|

#### 请求示例

```json
GET /api/v2/decoration/preview/info/{{id}}/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
        "id": 1,    //id
        "course": "12",//频道id
        "enterprise": "2",//企业id
        "preview_show": false,//是否开启功能
        "medias": "2",//关联的媒体库id
        "media_url": "https://newtestcdn.youinsh.cn/staging/1",//媒体播放地址
        "create_time": "2019-10-29T14:43:42.096515"//创建时间
    }
}
```


## 频道装修--视频预告回放功能新建，或修改
```
POST /api/v2/decoration/preview/edit/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|course|`str`|是|频道id|
|preview_show|`int`|否|是否显示，0:不开启，1:开启|
|medias|`str`|否|关联的媒体库媒体id|
```
如若为新建，则3个参数都必须有，
如为修改，则带入修改的字段
```

#### 请求示例
```json
POST /api/v2/decoration/preview/edit/

Content-Type: application/json
{
    "course": 12,
    "medias": 2,
    "preview_show": 1
}
```
### 返回
```json
{
    "result": {
        "id": 1,
        "course": "12",
        "enterprise": "2",
        "preview_show": true,
        "medias": "2",
        "media_url": "https://newtestcdn.youinsh.cn/staging/1",
        "create_time": "2019-10-29T14:43:42.096515"
    },
    "code": 200,
    "msg": "success"
}
```


## 频道装修--问卷-题库创建题目
```
POST /api/v2/decoration/questionnaire/create_category/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|question_type|`str`|是|题库类型，que：问卷，exam：考试，link：外链|
|question_title|`str`|是|问卷的标题|
|link|`str`|否|当类型为外链，外链的地址|

#### 请求示例
```json
POST /api/v2/decoration/questionnaire/create_category/

Content-Type: application/json
{
    "question_type": "link",
    "question_title": "外链1",
    "link":"https://baidu.com/link/"
}
```
### 返回
```json
{
    "result": {
        "id": 3,
        "questionnaire": null,
        "enterprise": "2",
        "question_type": "link",
        "question_title": "外链1",
        "active": 1,
        "link": "https://baidu.com/link/",
        "create_time": "2019-11-06T13:15:46.829639"
    },
    "msg": "success",
    "code": 200
}
```

## 频道装修--问卷-问卷题目列表
```
GET /api/v2/decoration/questionnaire/short_list/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json
GET /api/v2/decoration/questionnaire/short_list/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": [
        {
            "id": 1,//问卷题目id
            "enterprise": "2",//关联企业id
            "question_type": "que",//问卷题目类型
            "question_title": "问卷修改1",//问卷标题
            "active": 1,//是否被删除，0:已经删除，1:状态正常
            "link": null,//外链的地址
            "create_time": "2019-11-06T10:49:14.983432"//创建时间
        },
        {
            "id": 2,
            "enterprise": "2",
            "question_type": "exam",
            "question_title": "考试1",
            "active": 1,
            "link": null,
            "create_time": "2019-11-06T10:49:50.140780"
        },
        {
            "id": 3,
            "enterprise": "2",
            "question_type": "link",
            "question_title": "外链1",
            "active": 1,
            "link": "https://baidu.com/link/",
            "create_time": "2019-11-06T13:15:46.829639"
        }
    ]
}
```


## 频道装修--问卷-修改问卷题目
```
POST /api/v2/decoration/questionnaire/up_category/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`int`|是|问卷题目id|
|question_title|`str`|是|问卷的标题|
|active|`int`|是|1:正常，0:删除|
|link|`str`|否|当类型为外链，外链的地址|

#### 请求示例
```json
POST /api/v2/decoration/questionnaire/up_category/{{id}}/

Content-Type: application/json
{
    "question_title": "问卷标题",
    "active": 1,
    "link":"https://baidu.com/link/"
}
```
```
修改哪个参数带入哪个参数，当删除只需要带入active为0
```
### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {
        "id": 1,
        "enterprise": "2",
        "question_type": "que",
        "question_title": "问卷修改1",
        "active": 1,
        "link": null,
        "create_time": "2019-11-06T10:49:14.983432"
    }
}
```


## 频道装修--问卷-新建题目内容
```
POST /api/v2/decoration/questionnaire/create_question/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|


#### 请求示例
```json
POST /api/v2/decoration/questionnaire/create_question/

Content-Type: application/json
[
    {//添加报名信息，姓名
        "quecon_type": "registration",//类型固定为registration
        "category_id":2,//关联的题目id
        "title":"姓名",//显示的名称
        "must_fill":1,//是否必须填
        "sort":1//排序越小越靠前
    },
    {//添加报名信息，手机号码
        "quecon_type": "registration",//类型固定为registration
        "category_id":2,//关联的题目id
        "title":"手机号码",//显示的名称
        "must_fill":1,//是否必须填
        "send_code":1,//是否发送验证码
        "sms_alerts":1,//是否短信提醒
        "sort":2
    },
    {//添加单选题目
        "quecon_type": "single",//单选固定为：single
        "category_id":2,//题目id
        "option_title":"考试单选第一题",//单选题的题目
        "must_fill":1,//是否必须填
        "allow_text":1,//是否允许填写答案
        "score":10,//此题分数
        "sort":3,//排序
        "options":[//题目的选项
        	{
        		"content":"考试选项a",//选项内容
        		"is_correct":1,//是否是正确答案
        		"sort":1//排序
        	},
        	{
        		"content":"考试选项b",
        		"is_correct":0,
        		"sort":2
        	},
        	{
        		"content":"考试选项c",
        		"is_correct":0,
        		"sort":3
        	},
        	{
        		"content":"考试选项d",
        		"is_correct":0,
        		"sort":4
        	}
        	]
    },
    {//添加多选题
        "quecon_type": "multiple",//多选题固定，multiple
        "category_id":2,//题目id
        "option_title":"考试多选第一题",//多选题目内容
        "must_fill":0,//是否必填
        "allow_text":0,//是否可以填写答案
        "score":20,//分数
        "sort":5,//排序
        "options":[//选项
        	{
        		"content":"考试选项a3",//选项内容
        		"is_correct":1,//是否正确答案
        		"sort":1//排序
        	},
        	{
        		"content":"考试选项b3",
        		"is_correct":1,
        		"sort":2
        	},
        	{
        		"content":"考试选项c3",
        		"is_correct":0,
        		"sort":3
        	},
        	{
        		"content":"考试选项d3",
        		"is_correct":0,
        		"sort":4
        	}
        	]
    },
    {//问答题
    	"quecon_type": "answer",//问答题固定，answer
        "category_id":2,//题目id
        "option_title":"考试问答第一提",//题目内容
        "must_fill":0,//是否必填
        "allow_text":0,//是否允许填写答案
        "score":20,//分数
        "sort":6//排序
    }
]
```
```
添加哪种题型，带入哪种题型的参数
```
### 返回
```json
{
    "code": 200,
    "result": {},
    "msg": "success"
}
```

## 频道装修--问卷-开启或者关闭问卷功能
```
POST /api/v2/decoration/questionnaire/main/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|course|`int`|是|频道id|
|show_active|`int`|是|是否显示，0:不开启，1:开启|
|que_position|`str`|是|问卷显示在直播进入前还是直播中，before：观看前显示，ining：观看时显示|
|name|`str`|是|显示的问卷功能性名称|
|questionnaire_category|`int`|是|绑定的题目id|
```
如若为新建，则3个参数都必须有，
如为修改，则带入修改的字段
```

#### 请求示例
```json
POST /api/v2/decoration/questionnaire/main/

Content-Type: application/json
{
    "course": 12,
    "que_position": "before",
    "show_active": 1,
    "name": "张某某",
    "questionnaire_category":1
}
```
### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
        "id": 10,//id
        "course": "12",//频道id
        "questionnaire_category": "1",//绑定的题目id
        "enterprise": "2",//企业id
        "user": "6",//创建的用户id
        "show_active": true,//是否开启
        "que_position": "before",//问卷显示时机
        "image": null,//暂不处理图片
        "name": "张某某",//功能性名称
        "description": null,//简介
        "create_time": "2019-11-05T15:17:15.286194"//创建时间
    }
}
```


## 频道装修--问卷-获取题目的具体内容
```
GET /api/v2/decoration/questionnaire/info/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json
GET /api/v2/decoration/questionnaire/info/{{id}}/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {
        "id": 2,//题目id
        "enterprise": "2",//关联的企业id
        "question_type": "exam",//题目类型 que:问卷,exam:考试,link:外链
        "question_title": "考试1",//标题
        "active": 1,//是否启用
        "link": null,//外链地址
        "question": [//题目内容
            {//报名信息
                "id": 9,
                "information": "3",//报名功能表的id
                "title": "姓名",//内容标题
                "must_fill": 1,//是否必填
                "send_code": 0,//是否发送验证码
                "sms_alerts": 0,//是否发送短信提示
                "sort": 1,//排序
                "active": 1,//是否启用
                "questioncon_type": "exam_info"//报名的固定类型
            },
            {
                "id": 10,
                "information": "3",//报名功能表的id
                "title": "手机号码",
                "must_fill": 1,
                "send_code": 1,
                "sms_alerts": 1,
                "sort": 2,
                "active": 1,
                "questioncon_type": "exam_info"//报名的固定类型
            },
            {
                "id": 16,//此题目的id
                "question_category": "2",//绑定的问卷id
                "questioncon_type": "single",//题目类型single：单选，multiple：多选，answer：问答
                "option_title": "考试单选第一题",//题目内容
                "must_fill": 1,//否是必填
                "allow_text": 1,//是否允许填写答案
                "score": 10,//分数
                "active": 1,//是否启用
                "sort": 3,//排序
                "options": [//选项
                    {
                        "id": 33,//选项id
                        "content": "考试选项a",//选项内容
                        "is_correct": true,//是否是正确答案
                        "sort": 1//排序
                    },
                    {
                        "id": 34,
                        "content": "考试选项b",
                        "is_correct": false,
                        "sort": 2
                    },
                    {
                        "id": 35,
                        "content": "考试选项c",
                        "is_correct": false,
                        "sort": 3
                    },
                    {
                        "id": 36,
                        "content": "考试选项d",
                        "is_correct": false,
                        "sort": 4
                    }
                ]
            },
            {
                "id": 17,
                "question_category": "2",
                "questioncon_type": "single",
                "option_title": "考试单选第二题",
                "must_fill": 0,
                "allow_text": 0,
                "score": 20,
                "active": 1,
                "sort": 4,
                "options": [
                    {
                        "id": 37,
                        "content": "考试选项a2",
                        "is_correct": false,
                        "sort": 1
                    },
                    {
                        "id": 38,
                        "content": "考试选项b2",
                        "is_correct": true,
                        "sort": 2
                    },
                    {
                        "id": 39,
                        "content": "考试选项c2",
                        "is_correct": false,
                        "sort": 3
                    },
                    {
                        "id": 40,
                        "content": "考试选项d2",
                        "is_correct": false,
                        "sort": 4
                    }
                ]
            },
            {
                "id": 18,
                "question_category": "2",
                "questioncon_type": "multiple",
                "option_title": "考试多选第一题",
                "must_fill": 0,
                "allow_text": 0,
                "score": 20,
                "active": 1,
                "sort": 5,
                "options": [
                    {
                        "id": 41,
                        "content": "考试选项a3",
                        "is_correct": true,
                        "sort": 1
                    },
                    {
                        "id": 42,
                        "content": "考试选项b3",
                        "is_correct": true,
                        "sort": 2
                    },
                    {
                        "id": 43,
                        "content": "考试选项c3",
                        "is_correct": false,
                        "sort": 3
                    },
                    {
                        "id": 44,
                        "content": "考试选项d3",
                        "is_correct": false,
                        "sort": 4
                    }
                ]
            },
            {
                "id": 19,
                "question_category": "2",
                "questioncon_type": "answer",
                "option_title": "考试问答第一提",
                "must_fill": 0,
                "allow_text": 0,
                "score": 20,
                "active": 1,
                "sort": 6,
                "options": []
            }
        ],
        "create_time": "2019-11-06T10:49:50.140780"
    }
}
```



## 频道装修--问卷-提交答案
```
POST /api/v2/decoration/questionnaire/create_multiple/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

```
如若为新建，则3个参数都必须有，
如为修改，则带入修改的字段
```

#### 请求示例
```json
POST /api/v2/decoration/questionnaire/create_multiple/

Content-Type: application/json
{
	"category_id":2,//问卷的id
	"response":[
		{
			"information_content": 9,//报名功能选项表的id
			"questioncon_type":"exam_info",//当存在填写报名信息，固定type
			"information":3,//报名关联当报名表
			"content": "张军",//填写内容
			"option_id":""//此参数当为报名不用带入。或者带入空
		},
		{
			"information_content": 10,
			"questioncon_type":"exam_info",
			"information":3,
			"content": "15751100962",
			"option_id":""
		},
		{
			"question_id": 16,//此条题目的id
			"questioncon_type":"single",//当为单选
			"content": "",//选择题内容为空
			"option_id":33,//提交选项的id
		},
		{
			"question_id": 17,
			"questioncon_type":"multiple",//多选
			"content": "",
			"option_id":37,
		},
		{
			"question_id": 17,
			"questioncon_type":"multiple",
			"content": "",
			"option_id":38,
		},
		{
			"question_id": 18,
			"questioncon_type":"multiple",
			"content": "",
			"option_id":41,
		},
		{
			"question_id": 18,
			"questioncon_type":"multiple",
			"content": "",
			"option_id":42,
		},
		{
			"question_id": 19,
			"questioncon_type":"answer",//问答
			"content": "回答文艺",
			"option_id":"",
		}
		]
}
```
### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
    }
}
```



## 频道装修--问卷-报名发送验证码
```
POST /api/v2/base/send_message_code/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|phone|`str`|是|手机号码|
|operate|`str`|是|固定为 6|
|content_type|`str`|是|问卷固定为 que|
|content_id|`int`|是|问卷id|
```
如若为新建，则3个参数都必须有，
如为修改，则带入修改的字段
```

#### 请求示例
```json
POST /api/v2/base/send_message_code/

Content-Type: application/json
{
	"phone":"17521028236",
	"operate":"6",
	"content_type":"que",
	"content_id":2
}
```
### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {}
}
```



## 频道装修--问卷-获取消费记录
```
POST /api/v2/analysis/purchase_record/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|content_type|`str`|是|问卷固定为 que|
|content_id|`int`|是|问卷id|
```
如若为新建，则3个参数都必须有，
如为修改，则带入修改的字段
```

#### 请求示例
```json
POST /api/v2/analysis/purchase_record/

Content-Type: application/json
{
	"content_type":"que",
	"content_id":2
}
```
### 返回
```json
{
    "previous": null,
    "next": null,
    "count": 2,
    "code": 200,
    "result": {
        "all_money": "0.02",//总消费额
        "response": [
            {
                "id": 1,
                "enterprise": "2",//企业id
                "user": "6",//消费用户
                "phone": "17521028236",//手机号码
                "send_success": 1,//是否发送成功
                "content_type": "que",//消费的类别，问卷固定为que
                "content_id": "2",//消费类别绑定的问卷的id
                "pay_money": "0.01",//消费金额
                "create_time": "2019-11-07T15:46:22.679458"//消费时间
            },
            {
                "id": 2,
                "enterprise": "2",
                "user": "6",
                "phone": "12221",
                "send_success": 1,
                "content_type": "que",
                "content_id": "2",
                "pay_money": "0.01",
                "create_time": "2019-11-07T15:46:22.679458"
            }
        ]
    },
    "msg": "success"
}
```
