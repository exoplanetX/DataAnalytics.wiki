R基础包的特点
***

R语言的基础功能是利用C写成的，可以观察安装目录当中存在许多.c的文件。 调用R基础包中的函数时运行速度相对较快，这也是继承了C程序速度快的特点，但是多数packages中的函数就没有这么快了。这个快慢对于人的感觉来说多数时候是感觉不到的，只有在程序较大时会比较明显。   
R中常用的包（不包括基础包）：  
dplyr：全称A Grammar of Data Manipulation  
URL：	http://dplyr.tidyverse.org ， https://github.com/tidyverse/dplyr