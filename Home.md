## AnySense_7688 Applications

### 1. Indoor Air Quality Monitoring

* Hardware: [[Wiring detail](https://github.com/cclljj/AnySense_7688/blob/master/doc/AnySense_7688-G3-S8-THL.pdf)]
  * Plantower PMS3003
    * http://www.plantower.com/en/content/?107.html
    * http://www.ebay.com/itm/Digital-Universal-Particle-Concentration-Laser-Sensor-PMS3003-PM1-0-PM2-5-PM10-/371944686698
    * https://world.taobao.com/item/524354135798.htm
  * SenseAir S8
    * http://www.senseair.com/products/oem-modules/senseair-s8/
    * http://www.icshop.com.tw/product_info.php/products_id/24979
  * CJMCU - HTU21D+BMP180+BH1750FVI 
    * https://world.taobao.com/item/43267122327.htm
    * http://www.icshop.com.tw/product_info.php/products_id/22374
    * https://www.amazon.com/Icstation-BH1750FVI-Temperature-intensity-Sensor/dp/B01JZ8PPMA
    * http://www.ebay.com/itm/CJMCU-HTU21D-BMP180-BH1750FVI-Temperature-Humidity-Barometric-Sensor-/252876214351

* AnySense Configuration

  Please edit the file "AnySense_config.py" with the following lines:
  ```
  import pm_g3 as pm_sensor
  import th_htu21d as tmp_sensor
  import light_bh1750fvi as light_sensor
  import co2_s8 as gas_sensor

  Sense_PM = 1
  Sense_Tmp = 1
  Sense_Light = 1
  Sense_Gas = 1
  ```