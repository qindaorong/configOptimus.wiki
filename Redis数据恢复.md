# 数据恢复
## 与数据库无关的数据恢复
###   需要在新的Redis启动之前将需要恢复的数据的Redis的持久化配置文件_dump.rdb_上传至新的Redis服务的目录中，如部署文档中的redis-develop/data目录下

##  与数据库关联的数据恢复，目前只有Number Code逻辑的数据需要使用此方法恢复
-  从redis的DBIndex 16恢复数据至数据库 --> application-xx.yml numberCode.from 由redis修改成database时候
```
-- init number code value from redis
-- Order Number
UPDATE wiz_numbercode
SET value = (
	SELECT max(cast(substr(info.order_number, 2, 7) AS SIGNED)) - 90000
	FROM wiz_order AS info
)
WHERE id = 'Job';
-- Invoice Number
UPDATE wiz_numbercode
SET value = (
	SELECT max(cast(substr(info.invoce_number, 2, 7) AS SIGNED)) - 90000
	FROM wiz_invoice AS info
)
WHERE id = 'Invoice';
-- Offer Number
UPDATE wiz_numbercode
SET value = (
	SELECT max(cast(substr(info.offer_number, 2, 7) AS SIGNED)) - 90000
	FROM wiz_offer AS info
)
WHERE id = 'Offer';
-- Payout Number
UPDATE wiz_numbercode
SET value = (
	SELECT max(cast(substr(info.payout_number, 2, 7) AS SIGNED)) - 90000
	FROM wiz_payout AS info
)
WHERE id = 'Payout';
-- Shipment Number
UPDATE wiz_numbercode
SET value = (
	SELECT max(cast(substr(info.shippment_number, 2, 7) AS SIGNED)) - 90000
	FROM wiz_shippment AS info
)
WHERE id = 'Shipment';
-- User Number
UPDATE wiz_numbercode
SET value = (
	SELECT max(cast(substr(info.maxNumber, 2, 7) AS SIGNED)) - 90000
	FROM (
		     SELECT MAX(trucker_number) AS maxNumber
		     FROM wiz_trucker
		     WHERE trucker_number LIKE 'U%'
		     UNION (
			     SELECT max(shipper_number) AS maxNumber
			     FROM wiz_shipper
		     )
	     ) AS info
)
WHERE id = 'User';
-- Fleet Number
UPDATE wiz_numbercode
SET value = (
	SELECT max(cast(substr(info.fleet_number, 2, 7) AS SIGNED)) - 90000
	FROM wiz_fleetaccount AS info
)
WHERE id = 'Fleet';
-- FleetDriver Number
UPDATE wiz_numbercode
SET value = (
	SELECT max(cast(substr(info.trucker_number, 2, 7) AS SIGNED)) - 90000
	FROM wiz_trucker AS info
	WHERE info.fleet_driver_flag = TRUE
)
WHERE id = 'FleetDriver';
-- BOL Number
UPDATE wiz_numbercode
SET value = (
	SELECT max(cast(substr(info.maxNumber, 2, 7) AS SIGNED)) - 90000
	FROM (
		     SELECT max(job.bol_number) AS maxNumber
		     FROM wiz_order AS job
		     WHERE job.bol_number IS NOT NULL
		     UNION ALL
		     SELECT max(tenderdraft.bol_number) AS maxNumber
		     FROM wiz_tenderdraft AS tenderdraft
		     WHERE tenderdraft.bol_number IS NOT NULL
		     UNION ALL
		     SELECT max(shippment.bol_number) AS maxNumber
		     FROM wiz_shippment AS shippment
		     WHERE shippment.bol_number IS NOT NULL
	     ) AS info
)
WHERE id = 'BOL';
```
-  从数据库同步Number Code至Redis，以下操作只生成命令，需要手动在redis-cli命令行执行 --> application-xx.yml numberCode.from 由database修改成redis时候
```
-- init redis number code from database
SELECT concat('SET ', upper(numbercode.id), '_SEQUENCE', ' ', numbercode.value + 90000)
FROM wiz_numbercode AS numbercode
WHERE numbercode.id IN ('Invoice', 'Job', 'Offer', 'Payout', 'Shipment', 'User', 'Fleet', 'FleetDriver', 'BOL');

-- init redis coupon applying count from database
SELECT CONCAT('SET ', co.promotion_code, ' ', COUNT(1))
FROM pro_coupon AS cou LEFT JOIN pro_promotion_code_info AS co ON cou.promotion_code_info_id = co.id
GROUP BY promotion_code
```

- 另外Carrier Invoice Number在数据库中没有初始化，所以Carrier Invoice Number需要单独同步数据