Welcome to the LCD8812K4- 驱动wiki!
<br>食用方式：在函数头前使用 Ht1621_Init(); LCD_init();两个函数对该液晶进行初始化，
                 <br>为了能够正常使用还得用Ht1621WrAllData(0,Ht1621Tab,16);函数对液晶的段划部分进行清屏
                 <br>LCD_disp_string(x,y,"string")是1601的写入函数
                 <br>其中段划部分我已写好数字的写入函数，用bignum(address,number);即可写入对应位置的对应数字
                 <br>还有右下角的小数字是innumber(address,number);
                 上面的特殊符号没写，详如果需要的话就参阅README.md自己补全