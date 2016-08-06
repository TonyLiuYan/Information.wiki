> 可交割券数据类型

> 类名：FixedRateBondInfo

> 简单的类结构（存在继承字段）

    public string TradeId { get; protected set; }
    public string StartDate { get; set; }
    public string MaturityDate { get; set; }
    public string Calendar { get; set; }
    public string PaymentFrequency { get; set; }
    public bool StickToEom { get; set; }
    public string PaymentStub { get; set; }
    public double Notional { get; set; }
    public string Currency { get; set; }
    public string AccrualDayCount { get; set; }
    public string DayCount { get; set; }
    public string AccrualBusinessDayConvention { get; set; }
    public string PaymentBusinessDayConvention { get; set; }
    public string Settlment { get; set; }
    public string TradingMarket { get; set; }
    public bool IsZeroCouponBond { get; set; }
    public double IssuePrice { get; set; }
    public string FirstPaymentDate { get; set; }
    public Dictionary<string, double> AmoritzationInDate { get; set; }
    public Dictionary<int, double> AmoritzationInIndex { get; set; }
    public SimpleCfValuationParameters ValuationParamters { get; set; }
    public double FixedCoupon { get; set; }

> 字段说明

字段| 类型 | 描述 | 示例|备注
---|---|---|---|---
TradeId  | string  | 合约号|160002.IB|
StartDate  | string  | 开始日期|2016-01-14|
MaturityDate  | string  | 到期日期|2021-01-14|
Calendar  | string  | 交易场所假期日历|Chn_ib|
PaymentFrequency  | string  | 付息频率|Annual|默认值：SemiAnnual
PaymentStub  | string  | 付息周期|LongEnd|默认值：LongEnd
Notional  | double  | 名义本金|100|
Currency  | string  | 币种|CNY|默认值：CNY
DayCount  | string  | 计息时间|Act365|默认值：Act365
AccrualBusinessDayConvention  | string  | 应计日期准则|NONE|默认值：None
PaymentBusinessDayConvention  | string  | 支付日期准则|ModifiedFollowing|默认值：ModifiedFollowing
Settlment  | string  | 结算日|+0BD|默认值：+0BD
TradingMarket  | string  | 交易市场|ChinaInterBank|
FixedCoupon  | string  | 票息|2.53|实际传值计算应是：0.0253
ValuationParamters  | SimpleCfValuationParameters  | “固定”|new SimpleCfValuationParameters("IrrCurve", "", "FundingCurve");|

> 以数组形式初始化数据

    object[,] objFixed = new object[2, 14];
    objFixed[0, 0] = "TradeId";
    objFixed[0, 1] = "Notional";
    objFixed[0, 2] = "FixedCoupon";
    objFixed[0, 3] = "StartDate";
    objFixed[0, 4] = "MaturityDate";
    objFixed[0, 5] = "Calendar";
    objFixed[0, 6] = "PaymentFrequency";
    objFixed[0, 7] = "DayCount";
    objFixed[0, 8] = "TradingMarket";
    objFixed[0, 9] = "PaymentStub";
    objFixed[0, 10] = "Currency";
    objFixed[0, 11] = "AccrualBusinessDayConvention";
    objFixed[0, 12] = "PaymentBusinessDayConvention";
    objFixed[0, 13] = "Settlment";

    objFixed[1, 0] = "160002.IB";                    
    objFixed[1, 1] = "100";                          
    objFixed[1, 2] = "2.53";                         
    objFixed[1, 3] = "2016-01-14";                   
    objFixed[1, 4] = "2021-01-14";                   
    objFixed[1, 5] = "Chn_ib";                       
    objFixed[1, 6] = "Annual";                       
    objFixed[1, 7] = "Act365";                       
    objFixed[1, 8] = "ChinaInterBank";               
    objFixed[1, 9] = "LongEnd";                      
    objFixed[1, 10] = "CNY";                         
    objFixed[1, 11] = "NONE";                        
    objFixed[1, 12] = "ModifiedFollowing";           
    objFixed[1, 13] = "+0BD";                        

> 将数组形式转化成FixedRateBondInfo对象

    var fixedRateBondInfo = objFixed.ToArrayObj<FixedRateBondInfo>()[0];
	fixedRateBondInfo.ValuationParamters = new SimpleCfValuationParameters("IrrCurve", "", "FundingCurve");
	fixedRateBondInfo.FixedCoupon = bondInfo.FixedCoupon / 100;//此处应注意票息的转化

> 如同时转化多条可交割券信息数据

    object[,] objFixed = new object[3, 14];
    objFixed[0, 0] = "TradeId";
    objFixed[0, 1] = "Notional";
    objFixed[0, 2] = "FixedCoupon";
    objFixed[0, 3] = "StartDate";
    objFixed[0, 4] = "MaturityDate";
    objFixed[0, 5] = "Calendar";
    objFixed[0, 6] = "PaymentFrequency";
    objFixed[0, 7] = "DayCount";
    objFixed[0, 8] = "TradingMarket";
    objFixed[0, 9] = "PaymentStub";
    objFixed[0, 10] = "Currency";
    objFixed[0, 11] = "AccrualBusinessDayConvention";
    objFixed[0, 12] = "PaymentBusinessDayConvention";
    objFixed[0, 13] = "Settlment";

    objFixed[1, 0] = "160002.IB";                    
    objFixed[1, 1] = "100";                          
    objFixed[1, 2] = "2.53";                         
    objFixed[1, 3] = "2016-01-14";                   
    objFixed[1, 4] = "2021-01-14";                   
    objFixed[1, 5] = "Chn_ib";                       
    objFixed[1, 6] = "Annual";                       
    objFixed[1, 7] = "Act365";                       
    objFixed[1, 8] = "ChinaInterBank";               
    objFixed[1, 9] = "LongEnd";                      
    objFixed[1, 10] = "CNY";                         
    objFixed[1, 11] = "NONE";                        
    objFixed[1, 12] = "ModifiedFollowing";           
    objFixed[1, 13] = "+0BD";                        

    objFixed[2, 0] = "150002.IB";                    
    objFixed[2, 1] = "100";                          
    objFixed[2, 2] = "3.36";                         
    objFixed[2, 3] = "2015-01-22";                   
    objFixed[2, 4] = "2022-01-22";                   
    objFixed[2, 5] = "Chn_ib";                       
    objFixed[2, 6] = "Annual";                    
    objFixed[2, 7] = "Act365";                       
    objFixed[2, 8] = "ChinaInterBank";               
    objFixed[2, 9] = "LongEnd";                      
    objFixed[2, 10] = "CNY";                         
    objFixed[2, 11] = "NONE";                        
    objFixed[2, 12] = "ModifiedFollowing";           
    objFixed[2, 13] = "+0BD";

    var fixedRateBondInfo = objFixed.ToArrayObj<FixedRateBondInfo>();
    foreach (var bondInfo in fixedRateBondInfo)
    {
        bondInfo.ValuationParamters = new SimpleCfValuationParameters("IrrCurve", "", "FundingCurve");
        bondInfo.FixedCoupon = bondInfo.FixedCoupon / 100;//此处应注意票息的转化
    }


    