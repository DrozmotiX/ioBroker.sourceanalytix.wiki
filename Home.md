Welcome to the ioBroker SourceAnalytix wiki!

Purpose

Source Analytix provides you with capabilities to have a detailed track and trace about your energy consumption and delivery.
Based on data from your measurements (energy total) SourceAnalytix will calculate the consumed (or delivered) amount of energy and also it's related costs.

Current version 0.2.21 supports the following measurements :

* Electricity
  * Requires Energy Meter which provide current total amount consumed in wH or kWh
  * Wh values will always be transformed to kWh measurements in the object tree !
  * Able to split calculations in Day & Night prices (you meter must provide separate measurements to do !)


* Heat Pump
  * Requires Energy Meter which provide current total amount consumed in wH or kWh
  * Wh values will always be transformed to kWh measurements in the object tree !
  * Able to split calculations in Day & Night prices (you meter must provide separate measurements to do !)

* Gas
  * Requires flow meter which provides measurements in l or m3

* Water
  * Requires flow meter which provides measurements in l or m3