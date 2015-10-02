When building JavaScript and HTML5 based mobile apps, there is need to customize features for different operating systems and devices (phones, tablets and laptops).  This code provides a reliable way of doing this.

type ** procedure CHECK_DEVICE;**
protected procedure InitializeForm; override; procedure InitializeObject; override; 
**DEVICE: string;**

**procedure TForm1.CHECK_DEVICE;**
**begin**
     **DEVICE:= 'DEVICE UNDETECTED';**
     **if w3_getIsIPad= TRUE THEN**
     **DEVICE:= 'IPAD';**
     **if w3_getIsIPhone= TRUE THEN**
     **DEVICE:= 'IPHONE';**
     **if w3_getIsIPod= TRUE THEN**
     **DEVICE:= 'IPOD';**
     **if w3_getIsAndroid= TRUE THEN**
     **DEVICE:= 'ANDROID';**
     **if w3_getIsInternetExplorer= TRUE THEN**
     **DEVICE:= 'WINDOWS';**

     **ISMOBILE:= 'NOT MOBILE';**
     **if w3_getIsMobile= TRUE THEN**
     **ISMOBILE:= 'MOBILE';**
**end;**