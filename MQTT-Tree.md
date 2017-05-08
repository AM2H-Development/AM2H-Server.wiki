root
* event
  * timer
    * state
      * second
      * minute
      * ...
  * env
    * state
      * dusk
      * dawn
      * rain
* loc
  * outside
    * state
      * temperature
         * 01
         * ...
      * humidity
        * 01
        * 02
      * light
        * 01
        * 02
      * ...
    * set
      * light1
  * room1
    * state
      * temperature
      * light
      * ...
    * set
      * light1
      * ....
   * room...
     * state
       * ...
     * set
       * ...
   * gasmeter
     * state
       * power
       * counter
       * displayCounterValue
       * lastCounterValue
     * set
       * displayCounterValue
   * powermeter
     * ...
   * pvmeter
     * ...
   * pvconverter
     * ...
   * heating
     * state
       * temperature
         * vl
         * rl
         * ...
     * set
       * ...
   * ventilation
     * ...
* dev
  * dev1
    * state
      * status : online/offline
      * channelConfig
        * temperature
          * 0 : akm/loc/room1/state/temperature/01 [R]
          * 1 : ...
        * humidity : akm/loc/room1/state/humidity/01
      * logger
    * set

Dev1 fährt hoch:

dev1 aboniert "akm/dev/dev1/state/channelConfig/#"
und schickt message
akm/dev/dev1/state/status : online
und last will akm/dev/dev1/state/status : offline
und bekommt
akm/dev/dev1/state/channelConfig/temperature/0 : akm/loc/room1/state/temperature/01
akm/dev/dev1/state/channelConfig/humidity/0 : akm/loc/room1/state/humidity/01

