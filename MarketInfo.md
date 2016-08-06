> 为QDP计算时候准备的MarketInfo数据类型

> 类名：MarketInfo

> 类结构

	public class MarketInfo
	{
		public MarketInfo()
		{
		}
	
		public MarketInfo(string marketName,
			string referenceDate = null,
			InstrumentCurveDefinition[] yieldCurveDefinitions = null,
			Dictionary<string, Dictionary<string, double>> historicalIndexRates = null,
			BondMktData[] bondDataDefinitions = null,
			CommodityMktData[] commodityDataDefinitions = null,
			VolSurfMktData[] volSurfaceDefinitions = null,
			StockMktData[] stockDataDefinitions = null,
			InstrumentCurveDefinition[] spcCurveDefinitions = null,
			FuturesMktData[] futuresMktDatas = null,
			bool doNotCache = false,
			bool overrideExisting = false
			)
		{
			MarketName = marketName;
			ReferenceDate = referenceDate;
			YieldCurveDefinitions = yieldCurveDefinitions ?? new InstrumentCurveDefinition[0];
			HistoricalIndexRates = historicalIndexRates ?? new Dictionary<string, Dictionary<string, double>>();
			BondMktDatas = bondDataDefinitions ?? new BondMktData[0];
			CommodityMktDatas = commodityDataDefinitions ?? new CommodityMktData[0];
			VolSurfMktDatas = volSurfaceDefinitions ?? new VolSurfMktData[0];
			StockMktDatas = stockDataDefinitions ?? new StockMktData[0];
			SpcCurveDefinitions = spcCurveDefinitions ?? new InstrumentCurveDefinition[0];
			FuturesMktDatas = futuresMktDatas ?? new FuturesMktData[0];
			DoNotCache = doNotCache;
			OverrideExisting = overrideExisting;
		}
	
		public string MarketName { get; set; }
		public string ReferenceDate { get; set; }
		public InstrumentCurveDefinition[] YieldCurveDefinitions { get; set; }
		public InstrumentCurveDefinition[] SpcCurveDefinitions { get; set; }
		public VolSurfMktData[] VolSurfMktDatas { get; set; }
		public Dictionary<string, Dictionary<string, double>> HistoricalIndexRates { get; set; }
		public BondMktData[] BondMktDatas { get; set; }
		public CommodityMktData[] CommodityMktDatas { get; set; }
		public StockMktData[] StockMktDatas { get; set; }
		public FuturesMktData[] FuturesMktDatas { get; set; }
		public bool DoNotCache { get; set; }
		public bool OverrideExisting { get; set; }
		public MktCacheConfig MktCacheConfig { get; set; }
		public MktBuildConfig MktBuildConfig { get; set; }
	}

> 字段说明


字段| 类型 | 描述 | 示例|备注
---|---|---|---|---
MarketName  | string  | 自定义名称||
ReferenceDate  | string  | 期货合约信息开仓日|“20160511”|
YieldCurveDefinitions  | InstrumentCurveDefinition[]  | ||通过指定方法获取数据
SpcCurveDefinitions  | InstrumentCurveDefinition[]  | ||
VolSurfMktDatas  | VolSurfMktData[]  | ||
HistoricalIndexRates  | Dictionary<string, Dictionary<string, double>>   | ||
BondMktDatas  | BondMktData[]  |债券信息||查看BondMktData.md文档
CommodityMktDatas  | CommodityMktData[]  | ||
StockMktDatas  | StockMktData[]  | ||
FuturesMktDatas  | FuturesMktData[]  |期货合约信息||查看FuturesMktData.md文档
DoNotCache  | bool  | 缓存相关||
OverrideExisting  | bool  | ||
MktCacheConfig  | MktCacheConfig  |超时相关||
MktBuildConfig  | MktBuildConfig  | ||

> 代码示例

    return new MarketInfo("tmpMarket")
    {
        ReferenceDate = tfScenario.OpenPositionDate,//期货信息的开仓日
        YieldCurveDefinitions = curveDefinition,//通过定义给出参数
        BondMktDatas = bondMktDataList.ToArray(),//债券信息
        FuturesMktDatas = futuresMktDate,//期货信息
        DoNotCache = true,//缓存相关
        MktCacheConfig = new MktCacheConfig(30, false)//超时相关
    };

> 属性YieldCurveDefinitions的数据获取，需要资金成本作为参数

    /// <summary>
    /// 
    /// </summary>
    /// <param name="fundingRate">资金成本</param>
    /// <returns></returns>
    private static InstrumentCurveDefinition[] GetYieldCurveDefinitions(double fundingRate)
    {
        CurveConvention curveConvention = new CurveConvention(
                                                 "curveConvention",//自定义名称
                                                 "CNY",//币种
                                                 "ModifiedFollowing",//支付日期准则
                                                 "Chn_ib",//交易场所假期日历
                                                 "Act365",//计息时间
                                                 "Simple",
                                                 "Linear"
                                                 );

        var irrCurveName = "IrrCurve";
        RateMktData[] irrRates = 
        {
			new RateMktData("1D", fundingRate, "Spot", "None", irrCurveName),
			new RateMktData("5Y", fundingRate, "Spot", "None", irrCurveName)
		};

        var fundingCurveName = "FundingCurve";
        RateMktData[] fundingRates = 
        {
			new RateMktData("1D", fundingRate,  "Spot", "None", fundingCurveName),
			new RateMktData("5Y", fundingRate,  "Spot", "None", fundingCurveName)
		};

        InstrumentCurveDefinition[] curveDefinition = 
        {
			new InstrumentCurveDefinition(irrCurveName, curveConvention, irrRates, "SpotCurve"),
			new InstrumentCurveDefinition(fundingCurveName, curveConvention, fundingRates, "SpotCurve")
		};
        return curveDefinition;
    }

> 属性FuturesMktDatas的数据获取

    /// <summary>
    /// 
    /// </summary>
    /// <param name="tradeId">期货ID</param>
    /// <param name="futuresPrice">期货价格</param>
    /// <returns></returns>
    private static FuturesMktData[] GetFuturesMktData(string tradeId, double futuresPrice)
    {
        FuturesMktData[] futuresMktDate = 
        {
			new FuturesMktData(tradeId, futuresPrice)
		};
        return futuresMktDate;
    }
