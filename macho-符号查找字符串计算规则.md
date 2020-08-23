1、lazy symbol 表 查看符号所在位置   
2、查看dynamic symbol表 会发现符号与lazy symbol表所在位置一样，将dynamic symbol表中的data字段换算成10进制  
3、查找symbol表对应的10进制位置，然后读取data字段，data字段代表在string table中的offset值   
4、string table首个地址加上上一步的偏移地址，就会发现所要找的字符串  
