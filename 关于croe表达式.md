如果是五分钟执行一次
`0 0/5 * * * ? *` <br>
`0 0/5 * * * ?` <br>
这两种都是对的。但是如果用到CronSequenceGenerator类去解析的话。一定要用第二种<br>
因为源码上说<br>
`The pattern is a list of six single space-separated fields: representing second, minute, hour, day, month, weekday. Month and weekday names can be given as the first three letters of the English names.`
<br>

<br>
<br>
<br>

**例子**：<br>
`final CronSequenceGenerator generator = new CronSequenceGenerator(cronSchedule);`<br>
1： 不可以是 `0 0/5 * * * ? *` 多了空格  因为他构造方法内部会有一个validate  按空格分解完之后成为一个数组 数组长度必须等于6<br>
2： 不可以是  `0 /5 * * * ?` 构造方法的validate会通过了 但是会在doParse(fields)方法内set时分秒周月年信息的时候 "/5"识别不了<br>


然后reminder的发送规律<br>
1：在settings表钟的scorecard.send 这个是triggerTime<br>
2：select (Now() - CAST(REQUEST_DATE_UTC AS SIGNED))/3600000 ----- 差了几个小时（会是小数）<br> 
3：(差了几个小时 % remiderhour) * 60 <= triggerTime<br>

`select ((Now()- CAST(REQUEST_DATE_UTC AS SIGNED))/3600000 % (remiderhour))* 60 <= triggerTime`
