如果是五分钟执行一次
0 0/5 * * * ?* <br>

如果
`final CronSequenceGenerator generator = new CronSequenceGenerator(cronSchedule);`<br>
需要注意下要把core表达式写标准<br>
1： 不可以是 `0 0/5 * * * ? *` 多了空格  因为他构造方法内部会有一个validate  按空格分解完之后成为一个数组 数组长度必须等于6<br>
2： 不可以是  `0 /5 * * * ?*` 构造方法的validate会通过了 但是会在doParse(fields)方法内set时分秒周月年信息的时候 "/5"识别不了<br>