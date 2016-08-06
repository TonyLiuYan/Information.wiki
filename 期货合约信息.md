> 期货合约数据类型

> 类名：BondFuturesInfo

> 简单的类结构（存在继承字段）

    public string TradeId { get; protected set; }
	public string StartDate { get; set; }
	public string MaturityDate { get; set; }
	public double Notional { get; set; }
	public string Calendar { get; set; }
	public string Currency { get; set; }
	public string DayCount { get; set; }
	public double NonimalCoupon { get; set; }
	public FixedRateBondInfo[] DeliverableBondInfos { get; set; }
	public SimpleCfValuationParameters ValuationParamters { get; set; }

> 字段说明

字段| 类型 | 描述 | 示例|备注
---|---|---|---|---
TradeId  | string  | 合约号|TF1612|
StartDate  | string  | 开始日期|2015-12-01|
MaturityDate  | string | 到期日期|2016-12-13|
Notional  | double  | 名义本金|10000000|
Calendar   | string | 交易场所假期日历|Chn|
Currency   | string | 币种|CNY|
DayCount   | string | 计息时间|Act365|
NonimalCoupon   | double  | 票息|0.03|默认值：0.03
DeliverableBondInfos   | FixedRateBondInfo[] | 可交割券信息|可交割券数组通过转换获取|
ValuationParamters    | SimpleCfValuationParameters | “固定”|new SimpleCfValuationParameters("IrrCurve", "", "FundingCurve");|

>以数组形式初始化数据

    object[,] objTfInfo = new object[2, 8];
    objTfInfo[0, 0] = "TradeId";
    objTfInfo[0, 1] = "StartDate";
    objTfInfo[0, 2] = "MaturityDate";
    objTfInfo[0, 3] = "Notional";
    objTfInfo[0, 4] = "Calendar";
    objTfInfo[0, 5] = "Currency";
    objTfInfo[0, 6] = "DayCount";
    objTfInfo[0, 7] = "NonimalCoupon";

    objTfInfo[1, 0] = "TF1612";
    objTfInfo[1, 1] = "2015-12-01";
    objTfInfo[1, 2] = "2016-12-13";
    objTfInfo[1, 3] = "10000000";
    objTfInfo[1, 4] = "Chn";
    objTfInfo[1, 5] = "CNY";
    objTfInfo[1, 6] = "Act365";
    objTfInfo[1, 7] = "0.03";

>将数组形式转化成BondFuturesInfo对象

    BondFuturesInfo tf = objTfInfo.ToArrayObj<BondFuturesInfo>()[0];//可同时转换多条数据
    tf.DeliverableBondInfos = fixedRateBondInfo;//此处赋予可交割券的数据
    tf.ValuationParamters = new SimpleCfValuationParameters("IrrCurve", "", "FundingCurve");//固定值

> 如同时转化多条期货信息数据

    object[,] objTfInfo = new object[3, 8];
    objTfInfo[0, 0] = "TradeId";
    objTfInfo[0, 1] = "StartDate";
    objTfInfo[0, 2] = "MaturityDate";
    objTfInfo[0, 3] = "Notional";
    objTfInfo[0, 4] = "Calendar";
    objTfInfo[0, 5] = "Currency";
    objTfInfo[0, 6] = "DayCount";
    objTfInfo[0, 7] = "NonimalCoupon";

    objTfInfo[1, 0] = "TF1612";
    objTfInfo[1, 1] = "2015-12-01";
    objTfInfo[1, 2] = "2016-12-13";
    objTfInfo[1, 3] = "10000000";
    objTfInfo[1, 4] = "Chn";
    objTfInfo[1, 5] = "CNY";
    objTfInfo[1, 6] = "Act365";
    objTfInfo[1, 7] = "0.03";

    objTfInfo[2, 0] = "TF1609";
    objTfInfo[2, 1] = "2015-12-01";
    objTfInfo[2, 2] = "2016-12-13";
    objTfInfo[2, 3] = "10000000";
    objTfInfo[2, 4] = "Chn";
    objTfInfo[2, 5] = "CNY";
    objTfInfo[2, 6] = "Act365";
    objTfInfo[2, 7] = "0.03";

    BondFuturesInfo tf = objTfInfo.ToArrayObj<BondFuturesInfo>();
    foreach (var t in tf)
	{
		t.DeliverableBondInfos = fixedRateBondInfo;//可交割券信息
		t.ValuationParamters = new SimpleCfValuationParameters("IrrCurve", "", "FundingCurve");//固定值
	}
 	
    