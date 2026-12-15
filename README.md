# 基于SpringBoot+Vue的即时零售门店拣货与骑手调度系统

**项目编号** `NEW-021`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-021，基于SpringBoot+Vue的即时零售门店拣货与骑手调度系统」。具体材料以回复为准。

## 项目简介

把订单接入、智能分单、拣货波次、打包复核、骑手指派与轨迹跟踪打通，按承诺时效倒排优先级，超时风险订单提前预警，门店与骑手在一个界面对齐。

即时零售承诺 30 分钟送达，但门店拣货靠店员看单子跑，骑手在门口等。一旦爆单，拣货顺序没人管、超时订单也没有预警，履约率全靠运气。

#### 适用角色

- **顾客**　下单、查看进度与骑手位置。
- **门店拣货员**　接单、按波次拣货、打包复核。
- **骑手**　接单、取货、配送、异常上报。
- **门店店长**　查看履约数据、调度与异常处理。

#### 核心功能

**分单与派单**

- **范围分单**　按门店覆盖半径与库存就近分配。
- **负载均衡**　骑手在手单量与距离综合排序。
- **爆单切换**　超阈值时自动扩大覆盖半径或置为不可下单。

**拣货作业**

- **波次生成**　同区域订单合并，按货位排序。
- **扫码复核**　逐件扫码，错拣即时提示。
- **缺货处理**　缺货即时通知顾客替换或退款。

**配送监控**

- **位置共享**　骑手端定时上报坐标。
- **超时预警**　承诺前 5 分钟未送达即预警。
- **异常上报**　交通、联系不上等情况上报并改派。

#### 业务流程与规则

**核心业务流程**

顾客下单，系统按门店覆盖范围与库存分单。订单进入拣货池，按承诺送达时间排序生成波次。拣货员按货位顺序拣货，扫码复核后打包。系统按骑手位置与负载指派，骑手到店取货。配送过程共享位置，超时前 5 分钟预警。签收后回传，异常订单进入售后流程。

**关键业务规则**

承诺送达时间由门店营业时间与运力共同计算，不接受手动篡改。拣货超时 5 分钟未完成，波次自动改派给空闲人员。同一骑手在手订单超过 5 单不再派单。缺货商品必须顾客确认替换或退款后才可继续拣货。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **前置仓门店**　相关记录包括门店名、地址、经度、纬度、覆盖半径米、空闲、繁忙、爆单。
- **订单**　相关记录包括订单号、门店、顾客、金额、承诺送达时间、待拣货、拣货中、待取货、配送中、已签收、已取消、收货地址。
- **拣货波次**　相关记录包括波次号、门店、拣货员、订单数、待拣、拣货中、已完成。
- **拣货明细**　相关记录包括波次、订单、商品、货位号、数量、是否已拣。
- **配送任务**　相关记录包括订单、骑手、指派时间、取货时间、送达时间、待接、已接、已取货、已送达、异常、异常说明。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用前置仓门店、订单、拣货波次定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-021/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-021/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-021/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-021/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-021/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-021/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-021/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-021/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-021/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-021/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-021/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-021/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-021/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-021/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-021/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-021/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-021/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-021/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-021/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-021/10.jpg)

### 功能要点

- 分单与派单

- 拣货作业

- 配送监控

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-021」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
