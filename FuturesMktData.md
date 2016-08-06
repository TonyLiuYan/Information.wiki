> 为MarketInfo准备的期货信息数据类型

> 类名：FuturesMktData

> 类结构

    public class FuturesMktData : MarketDataDefinition
	{
		public FuturesMktData(string futuresId,
			double futuresPrice)
			: base(futuresId)
		{
			FuturesId = futuresId;
			FuturesPrice = futuresPrice;
		}

		public FuturesMktData()
		{
		}

		public string FuturesId { get; set; }

		public double FuturesPrice { get; set; }
	}

> 字段说明

字段| 类型 | 描述 | 示例|备注
---|---|---|---|---
FuturesId  | string  | 期货ID|TF1612|
FuturesPrice  | double  | 期货价格|99.65|

> 代码示例

- 直接创建数据

    	FuturesMktData futuresMktData = new FuturesMktData("TF1612",99.65);



- 创建数组数据

    	FuturesMktData[] futuresMktData = {new FuturesMktData("TF1612",99.65)};

- 创建集合数据，并以数组形式返回

            List<FuturesMktData> futuresMktDataList=new List<FuturesMktData>();
            futuresMktDataList.Add(new FuturesMktData("TF1612", 99.65));
            FuturesMktData[] futuresMktData = futuresMktDataList.ToArray();