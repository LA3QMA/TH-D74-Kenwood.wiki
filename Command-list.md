Welcome to the TH-D74-Kenwood wiki!

Working on the command list to control the radio. Uploaded to the Yahoo group but adopted to github.
Adding TM-D710 and TH-D72 later

TH-D74 commands:

* DL	Dual Band Mode/Single Band Mode	
* ID	Radio Model.	
* AE	Radio serialnumber.	
* FV	Firmware version.	
* TY	Radio Type.	
* DW	Emulates the Microphone Down Key.	
* UP	Emulates the Microphone Up Key.	
* PC	Sets or reads the output power.	
* SQ	Sets or reads the squelch status.	
* BY	Reads the squelch status.	
* MR	Reads the memory channel number.
* RX	Sets the radio in receive.	
* TX	Sets the radio in transmit.	
* SR	Reset	
* BC	Sets or reads PTT and CTRL Band.	
* VM	Sets or reads Memory/VFO Mode.	
* RT	Set or read time	
* GP	Internal GPS on/off	
* GM	Radio/GPS mode	
* TN	TNC Status	
* CS	Callsign

* ME	Sets and reads the Memory channel	- different layout from TH-D72. Need help mapping it
* FO	Sets or reads the VFO channel.	- different layout from TH-D72. Need help mapping it

* new: BT - BlueTooth on/off. 0: off 1: on
* new: MS	- set/read position. 0: gps 1: position1 2: position2 etc
* new: AS	1200/9600bd - AS 0 and AS 1 ??
* new: FQ - set frequency
* new: AG	- returns 028 and 029 ??	
* new: AI	- AI 0 (controll off) AI 1 (returns feedback on frequencies etc) just like the TH-D7	
* new: BE	Sends APRS beacon returns N if not in TNC mode	
* new: BL	??	returns 2 -3
* new: BS	??	0 and 1
* new: DS	- My Callsign 1 to 6
* new: DC set slot,callsign,text
* new: FR	(fr 0 and fr 1) FM radio on/off	
* new: FT	- FT 0 (0, 1)	function?
* new: FS	- FS 0 (0,1,2,3)	fine step	
* new: GS	GPS sentence	
* new: GM	???	
* new: IO	- returns 0 or 1 function ???	
* new: LC	- Display  0: auto 1: auto dc 2: manual 3: on	
* new: MS	- ms 0 (0,1,2,3,4,5)	
* new: PT	- Beacon control 0: manual 1: ptt 2: auto 3: smartbeacon	
* new: PS	???	
* new: VG	 - VOX Gain 0-9
* new: SH filter cut off
* new: VD VOXdelay 0-6	
* new: VX	- VOX on/off 0: off 1: on	
* new: MD ???
* new: SM s-meter squelch
* new: RA attenuator
