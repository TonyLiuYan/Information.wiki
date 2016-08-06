> 为MarketInfo准备的债券信息属性类型

> 类名：BondMktData

> 类结构

    public class BondMktData : MarketDataDefinition
	{
		public BondMktData(string bondId,
			string priceQuoteType,
			double quote)
			: base(bondId)
		{
			BondId = bondId;
			PriceQuoteType = priceQuoteType;
			Quote = quote;
		}

		public BondMktData()
		{
		}

		public string BondId { get; set; }

		public string PriceQuoteType { get; set; }

		public double Quote { get; set; }
	}

> 字段说明

字段| 类型 | 描述 | 示例|备注
---|---|---|---|---
BondId  | string  | 债券ID|160002.IB|
PriceQuoteType  | string  | 指定数据类型|Ytm、Dirty、Clean|Ytm（收益率）、Dirty（全价）、Clean（净价）
Quote  | double  | 对应的数值||

> 代码示例

- 直接创建数据

    	BondMktData bondMktData = new BondMktData("160002.IB", "Ytm",0.2653);

- 创建数组数据
	
	    BondMktData[] bondMktData =
	    {
	        new BondMktData("160002.IB", "Ytm",0.026081),
	        new BondMktData("150002.IB", "Ytm",0.026383),
	        new BondMktData("120004.IB", "Ytm",0.02653)
	    };

- 创建集合数据，并以数组形式返回

        List<BondMktData> bondMktDataList = new List<BondMktData>();
        bondMktDataList.Add(new BondMktData("160002.IB", "Ytm", 0.026081));
        bondMktDataList.Add(new BondMktData("150002.IB", "Ytm", 0.026383));
        bondMktDataList.Add(new BondMktData("120004.IB", "Ytm", 0.02653));
        BondMktData[] bondMktData = bondMktDataList.ToArray();

