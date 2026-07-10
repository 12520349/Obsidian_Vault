
AT+CUSD=1,"*101#",15
Use AT&F0 to restore factory settings

AT+QURCCFG="urcport","uart1"
AT+QAUDRD?

AT+QAUDRD?
AT+QPSND=?
AT+QAUDRD?
AT+QFLST="*"
AT+QFDWL="RAM:record_11_44_56.wav"

+QFLST: "record_11_44_56.wav",144684
+QFLST: "RAM:incoming_call_20250911_091833.amr",78444



Revision: EC20CEHDLGR06A06M1G 
	    EC20CEHDLGR06A13M1G.zip
AT+QFDWL="RAM:incoming_call_20250911_091833.amr"

at+qflds="RAM"

AT+QFDWL="record_11_44_56.wav"


AT+QFDEL=\"RAM:*\"

update code, trong quá trình thực hiện AT command, nếu kết quả về trích xuất được iccid sẽ push mqtt lên server với topic `mqtt_udp_simcom` value {"port": Port , "ccid" : iccid}



AT+QFLST="*"
AT+QFDWL="RAM:record_11_44_56.wav"

+QFLST: "record_11_44_56.wav",144684
+QFLST: "RAM:incoming_call_20250911_091833.amr",78444
AT+QAUDRD?

AT+QFDWL="RAM:incoming_call_20250911_091833.amr"

at+qflds="RAM"

AT+QFDWL="record_11_44_56.wav"


AT+QFDEL=\"RAM:*\"

update code, trong quá trình thực hiện AT command, nếu kết quả về trích xuất được iccid sẽ push mqtt lên server với topic `mqtt_udp_simcom` value {"port": Port , "ccid" : iccid}