

事务transaction :
1.原子性：这件事情不可分割，  要么都成功 要么都失败
案例：
父母 -500     姐姐-1000
你   +500

2.隔离性：一个事务的执行不能被其他事务干扰
3.一致性：事务必须是使数据库从一个一致性状态变到另一个一致性状态。一致性与原子性是密切相关的。(多次执行 状态如一)
4.持久性：指一个事务一旦提交，它对数据库中数据的改变就应该是永久性的。接下来的其他操作或故障不应该对其有任何影响。 (持久化下来)


****mysql  数据库 采用事务自动提交的方式

开启事务:start transaction   -手动处理事务


Commit提交
    或
rollback回滚

******数据库只要没有接受到 commit 那么这个事务 不会提交
******事务处理 只能够 对dml语句 有效
----保存点 savepoint   -  dba
savepoint   sp1;
savepoint   sp2;
rollback to sp1;
commit;



视图:view   和 表 在查询上一样的，可以当成表  查询    
解决问题：
1、当表的数据比较大的时候 ，可以把常用数据生成虚拟表 ，以后查这个虚拟表  性能提高
2、有一些敏感信息或者保密信息，可以把敏感信息 踢掉， 然后生成虚拟表，以后查这个虚拟表
3、分割表，把一个表 分割成多个视图 ，针对不同应用

****性能 权限保护 敏感信息

视图定义:
视图是由查询结果形成的一张虚拟表
查看视图：
show table status where comment='view';

视图的创建语法:
  create view  视图名 as select 语句

create view  stu_view as select id,name from user;

create view  stu_city_view as select city,count(*) num from student group by city;


视图的删除语法:
Drop view 视图名

视图的修改：覆盖原始图  或者 你再建个新的
Alter view  视图名 as select xxxxxxx

***了解即可：  create view student_view as select * from student where id<5;   select name from student_view where id=3;
视图的algorithm
1.Merge  融入:select *from emp_view ==> select+select   select name from （select * from student where id<5） where id=3;
select * from exam_view2 where  id=3;==>select * from (select id,name from exam) t where t.id=3 

2.TEMPTABLE:Create view 视图名 as select 语句   ==>select *from emp_view
会创建一个临时表（视图）select+视图
select * from exam_view2 where  id=3;==>  Create view exam_view2  as select id,name from exam   select * from exam_view2 where  id=3;

3.UNDEFINED ：不指定哪种视图，数据库会根据自身情况，采用上述某一种。 mysql数据库默认采用这个方式


视图与 表：
1、视图可以改变表的数据  （视图中数据 与 原始表数据 一一对应 ）
2、视图中信息 与表的信息 不是 一一对应的 就不能该   分组函数  group by  。。。
3、原始表数据改变 影响视图

***视图就是一个查询的sql语句，不会在硬盘上留有记录
*****通常建的视图 都是  只读视图（查询）




索引:  书的目录            ****主要目的提高查询性能
索引：是针对数据所建立的列
作用：可以加速查询速度
负面影响：降低了增删改的速度
***建立索引的列的信息不能频繁更新


索引类型
普通索引:index         仅仅是加快查询速度
唯一索引:unique        列上的值不能重复   加快速度
主键索引:primary key   不能重复  不能为null  加快速度
         主键必唯一，但是唯一索引不一定是主键
         一张表上，只能有一个主键，但是可以有一个或多个唯一索引

全文索引:fulltext   停止词


查看一张表上所有索引
Show index from 表名；  show index from 表名 \G

show index from student \G

建立索引

Alter table 表名 add index/unique/fulltext [索引名](列名)；
Alter table 表名 add primary key(列名);//不要加索引名,因为主键只有一个

create index 索引名 on 表（列）
 
create index user_sname on user（sname)
删除索引

删除非主键索引：Alter table 表名 drop index 索引名;

删除主键：alter table 表名 drop primary key;

alter table employee  drop primary key
Alter table user drop index user_sname

了解：

查看匹配度
Select id,email,match (intro) against (‘health’) from member;

关于全文索引的用法
Match (全文索引名) against (‘keyword’);
例：
   Select * from member where match (intro) against (‘health’);

关于全文索引的停止词
全文索引不针对非常频繁的词做索引
如 this, is,you,my 等等


全文索引：在mysql的默认情况下，对于中文意义不大
因为英文有空格，标点符号来拆分单词，进而对单词进行索引
而对中文，没有空格来隔开单词，mysql无法识别每个中文词



索引的创建原则：  经常查询  值不变  值分散
1：不要过度索引
2：在where条件最频繁的列上加
3：尽量索引散列值，过于集中的值加索引意义不大
4. 列的数据一般不更新


**注意：
设有新闻表15列，10列上有索引，共500W行数据，如何快速导入？
1：把空表的索引全部删除
2：导入数据
3：数据导入完毕后，集中建索引。






存储过程：类似函数的一段代码，具有结构性 能够使用 if if-else  while 等
{代码}
*******mysql存储过程

函数：和存储过程一样，只是函数有返回值  function f（）{  return }


查看现有的存储过程
Show procedure status where db='';     Show procedure status \G 横着显示

删除存储过程
Drop procedure 存储过程的名字

调用存储过程
Call 存储过程名字（）;
excute

*****创建存储过程：
CREATE PROCEDURE 名称（参数） begin      end

分割符：
DELIMITER //    ---告诉数据库结束符号 改为 //  $

参数：

IN 输入参数:表示该参数的值必须在调用存储过程时指定，在存储过程中修改该参数的值不能被返回，为默认值      
OUT 输出参数:该值可在存储过程内部被改变，并可返回
INOUT 输入输出参数:调用时指定，并且可被改变和返回


1、IN参数例子
创建:


mysql > DELIMITER //  
mysql > CREATE PROCEDURE demo_in_parameter(IN p_in int)  
-> BEGIN   
-> SELECT p_in;   
-> SET p_in=2;   
-> SELECT p_in;   
-> END;   
-> //  
mysql > DELIMITER ; 
mysql > SET @p_in=1; 
mysql > CALL demo_in_parameter(@p_in);  
mysql> SELECT @p_in;  



******p_in虽然在存储过程中被修改，但并不影响@p_in的值(相等于copy一份进去操作)   按值传递
2、OUT参数例子
创建:
mysql > DELIMITER //  
mysql > CREATE PROCEDURE demo_out_parameter(OUT p_out int)  
-> BEGIN 
-> SELECT p_out;  
-> SET p_out=2;  
-> SELECT p_out;  
-> END;  
-> //  
mysql > DELIMITER ; 
执行结果:
mysql > SET @p_out=1;  
mysql > CALL demo_out_parameter(@p_out);  
mysql> SELECT @p_out; 
******值传不进去，可以更改 可以返回
3、 INOUT参数例子
创建:
mysql > DELIMITER //   
mysql > CREATE PROCEDURE demo_inout_parameter(INOUT p_inout int)   
-> BEGIN 
-> SELECT p_inout;  
-> SET p_inout=2;  
-> SELECT p_inout;   
-> END;  
-> //   
mysql > DELIMITER ; 
执行结果:
mysql > SET @p_inout=1;  
mysql > CALL demo_inout_parameter(@p_inout) ;  
mysql> SELECT @p_inout;
******可以传值，可以更改，可以返回   按引用（地址）传递

变量：
1、变量定义
DECLARE variable_name [,variable_name...] datatype [DEFAULT value];
其中，datatype为MySQL的数据类型，如:int, float, date, varchar(length)
例如:
DECLARE l_int int unsigned default 4000000;  
DECLARE l_numeric number(8,2) DEFAULT 9.95;  
DECLARE l_date date DEFAULT '1999-12-31';  
DECLARE l_datetime datetime DEFAULT '1999-12-31 23:59:59';  
DECLARE l_varchar varchar(255) DEFAULT 'This will not be padded';  
*****一般定义在存储过程、触发器、函数内部（临时变量）

2、用户变量：
 SET 变量名 = 表达式值 [,variable_name = expression ...]     SET @p_inout=1;  

 在MySQL客户端使用用户变量
mysql > SELECT 'Hello World' into @x;      ==   SET @x='Hello World';  
mysql > SELECT @x;
mysql > SET @p=1;  




 (1). 变量作用域
mysql > DELIMITER //  
mysql > CREATE PROCEDURE proc3()  
      begin 
      declare x1 varchar(5) default 'outer';  
      begin 
      declare x1 varchar(5) default 'inner';  
     select x1;  
      end;  
     select x1;  
     end;  
      //  
mysql > DELIMITER ;




BEGIN
	#Routbegin 
      declare x1 varchar(5) default 'outer';  
      begin 
      declare x1 varchar(5) default 'inner';  
      select x1;  
      end;  
     select x1;  

END



 (2). 条件语句
if-then -else语句 

mysql > DELIMITER //  
mysql > CREATE PROCEDURE proc2(IN parameter int)  
     -> begin 
     -> declare var int;  
     -> set var=parameter+1;  
     -> if var=0 then 
     -> insert into t values(17);                                                    
     -> end if;  
     -> if parameter=0 then 
     -> update t set s1=s1+1;  
     -> else 
     -> update t set s1=s1+2;  
     -> end if;  
     -> end;  
     -> //  
mysql > DELIMITER ; 


 case语句： 
mysql > DELIMITER //  
mysql > CREATE PROCEDURE proc4 (in parameter int)  
     -> begin 
     -> declare var int;  
     -> set var=parameter+1;  
     -> case var  
     -> when 0 then   
     -> insert into t values(17);  
     -> when 1 then   
     -> insert into t values(18);  
     -> else   
     -> insert into t values(19);  
     -> end case;  
     -> end;  
     -> //  
mysql > DELIMITER ; 


循环语句
Ⅰ. while ···· end while：      while（）
mysql > DELIMITER //  
mysql > CREATE PROCEDURE proc5()  
     -> begin 
     -> declare var int;  
     -> set var=0;  
     -> while var<6 do  
     -> insert into t values(var);  
     -> set var=var+1;  
     -> end while;  
     -> end;  
     -> //  
mysql > DELIMITER ; 


repeat···· end repeat：     do  while（）
它在执行操作后检查结果，而while则是执行前进行检查。
mysql > DELIMITER //  
mysql > CREATE PROCEDURE proc6 ()  
     -> begin   
     -> declare v int;  
     -> set v=0;  
     -> repeat  
     -> insert into t values(v);  
     -> set v=v+1;  
     -> until v>=5  
     -> end repeat;  
     -> end;  
     -> //  
mysql > DELIMITER ;  


loop ·····end loop:   break
loop循环不需要初始条件，这点和while 循环相似，同时和repeat循环一样不需要结束条件, leave语句的意义是离开循环。
mysql > DELIMITER //  
mysql > CREATE PROCEDURE proc7 ()  
     -> begin 
     -> declare v int;  
     -> set v=0;  
     -> LOOP_LABLE:loop  
     -> insert into t values(v);  
     -> set v=v+1;  
     -> if v >=5 then 
     -> leave LOOP_LABLE;  
     -> end if;  
     -> end loop;  
     -> end;  
     -> //  
mysql > DELIMITER ;  

****连上数据库 直接可以执行   效率高  安全 ，同一个存储过程 可以 共享一个事务


CREATE PROCEDURE test_sp4( )    
    BEGIN    
    DECLARE t_error INTEGER DEFAULT 0;    
    DECLARE CONTINUE HANDLER FOR SQLEXCEPTION SET t_error=1;    
    
        START TRANSACTION;    
   set autocommit = 0;  
            INSERT INTO t  VALUES(1111);       
            INSERT INTO tttt  VALUES(2222);       
    
        IF t_error = 1 THEN    
            ROLLBACK;    
        ELSE    
            COMMIT;    
        END IF;    
   select t_error;  
END  




CREATE PROCEDURE test_sp5( )    
    BEGIN    
    DECLARE t_error INTEGER DEFAULT 0;    
    DECLARE CONTINUE HANDLER FOR SQLEXCEPTION SET t_error=1;    
    
        START TRANSACTION;    
   set autocommit = 0;  
            INSERT INTO t  VALUES(1111);       
            INSERT INTO userinfo(username,job) VALUES('zs','yanfa');       
    
        IF t_error = 1 THEN    
            ROLLBACK;    
        ELSE    
            COMMIT;    
        END IF;    
   select t_error;  
END  


create procedure t_insert_table()  
begin  
    /** 标记是否出错 */  
    declare t_error int default 0;  
    /** 如果出现sql异常，则将t_error设置为1后继续执行后面的操作 */  
    declare continue handler for sqlexception set t_error=1; -- 出错处理  
    /** 显式的开启事务，它开启后，事务会暂时停止自动提交*/  
    -- start transaction;  
    /** 关闭事务的自动提交 */  
    set autocommit = 0;  

    insert into t_bom_test(parent_id,child_id) values('D','abc');  
 

    /** 标记被改变,表示事务应该回滚 */  
    if t_error=1 then  
        rollback; -- 事务回滚  
    else  
        commit; -- 事务提交  
    end if;  
    -- rollback;  
    -- commit;  
end$$  

    insert into t_trigger_test(name,age) values('zhangsan',null); 

触发器:trigger,枪击，扳击，引线的意思
*一触即发
作用：监视某种情况并触发某种操作

 观察一下场景
一个电子商城
商品表，g
主键	商品名	库存
1	电脑	28
2	自行车	12

订单表，o
订单主键	商品外键	购买数量
1			2	3
2			1	5

完成下单与减少库存的逻辑
Insert into o(gid,num) values(2,3);   //插入语句
Update g set goods_num=goods_num-3 where id=2;    //更新过程

这两个逻辑可以看成一个整体或者，insert --- 引来 update

用触发器可以解决上述问题
我们可以监视某表的变化，当发生某种变化时，触发某个操作


触发器:

能监视: 增.删.改
触发操作: 增.删.改

四个要素：

监视地点                    监视事件
table                      insert/update/delete

触发时间                     触发事件
after/before               insert/update/delete



创建触发器：
delimiter //   $
Create trigger triggerName
After/before insert/update/delete on 表名
For each row #这句话是固定的
Begin
Sql语句  #一句或多句，insert/update/delete范围内
End;




创建触发器的语法
create trigger 触发器名称
after/befor (触发时间)
insert/update/delete (监视事件)
on  表名 (监视地址) 
for each row
begin
sql1;
..
sqlN;
end

删除触发器的语法:                   查看触发器:
Drop trigger 触发器名;              show triggers;


如何在触发器引用行的值
对于insert而言，新增的行 用new来表示，
行中的每一列的值，用new.列名来表示

对于delete来说，原本有一行，后来被删除，
想引用被删除的这一行,用old,来表示old.列名,就可以引用被删除行中的值

对于update来说，
被修改的行，
修改前的数据,用old来表示,old.列名引用被修改之前行中的值
修改后的数据,用new来表示,new.列名引用被修改之后行中的值


例子:
#建立商品表
Create table g(
Id int,
Name varchar(10),
Num int
)charset utf8;
#建立订单表
Create table o(
Oid int,
Gid int,
Much int
)charset utf8;

Insert into g
Values
(1,'猪',22),
(2,'羊',19),
(3,'狗',12),
(4,'猫',8);
#0，添加订单，库存减少
Create trigger tg2
After insert on o
For each row
Begin
Update g set num = num-new.much where id = new.gid;
End$

1、添加订单：
Insert into o values(1,4,6)$
2、查看订单
3、查看商品表

#1，删除一个订单，库存相应增加
#监听地点 o表
#监听事件 delete
#触发事件 update
#触发时间 after
Create trigger tg3
After delete on o
For each row
Begin
Update g set num = num+old.much where id=old.gid;
End$
1、	删除订单
Delete from o where oid = 2$
2、	查看订单表
3、	查看商品表

#2，修改订单的数量时，库存相应改变
#监听地点 o表
#监听事件 update
#触发事件 update
#触发时间 after

Create trigger tg4
After update on o
For each row
Begin
Update g set num = num+old.much-new.much where id=old.gid;
End$
 
1、修改订单
   Update o set much = 5 where oid =1$
2、查看订单
3、查看商品表

触发器里before和after的区别
After是先完成数据的增,删,改再触发
触发的语句晚于监视的增,删,改,无法影响前面的增删改动作

Before是先完成触发,再增,删,改
触发的语句先于监视的增,删,改,发生,我们有机会判断,修改即将发生的操作.


应用场合：
1.当向一张表中添加或删除记录时，需要在相关表中进行同步操作。
比如，当一个订单产生时,订单所购的商品的库存量相应减少。

2.当表上某列数据的值与其他表中的数据有联系时。
比如，当某客户进行欠款消费，        -- 信用卡
可以在生成订单时通过设计触发器判断该客户的累计欠款是否超出了最大限度。

3.当需要对某张表进行跟踪时。
比如，当有新订单产生时，需要及时通知相关人员进行处理，
此时可以在订单表上设计添加触发器加以实现

典型案例:
对于所下订单进行判断,如果订单的数量>5,就认为是恶意订单，
强制把订单的商品数量改成5


#监听地点 o表
#监听事件 insert
#触发事件 update
#触发时间 before

#目的，触发时间先于监视事件发生，并判断监视事件的数据

Create trigger tg5
before insert on o
For each row
Begin
declare gnum int default 0;
select  Num into gnum  from g where id=4;

if new.much < gnum   then


If new.much > 5 then
   Set new.much = 5;

end if;
Update g set num = num-new.much where id = new.gid;
End if;
End$


Insert into o values (2,4,2)$
Select * from o$
Select * from g$

*****触发器现在使用的相对较少，很大程度被存储过程取代。





分页查询：
1、美化页面
2、提高查询性能（降低了数据库的IO吞吐量）

sqlserver: top    top10
mysql: limit
oracle: rowid 伪列

select * from student limit 3,5;  从第3条开始 ，查询 5条记录




级联操作：
1、级联查询：关联查询+外键

2、级联更新：
CREATE TABLE `user` (
  `id` int(4) NOT NULL,
   snum int(4) unique not null,	
  `sex` enum('f','m') DEFAULT NULL,
   PRIMARY KEY (`id`)
)


CREATE TABLE `userinfo` (
  `sn` int(4) NOT NULL AUTO_INCREMENT,
  `userid` int(4) NOT NULL,
  `info` varchar(20) DEFAULT NULL,
  PRIMARY KEY (`sn`),
  KEY `userid` (`userid`),
  CONSTRAINT `userinfo_ibfk_1` FOREIGN KEY (`userid`) REFERENCES `user` (`id`) 
) 

CREATE TABLE `userinfo` (
  `sn` int(4) NOT NULL AUTO_INCREMENT,
  `userid` int(4) NOT NULL,
  `info` varchar(20) DEFAULT NULL,
  PRIMARY KEY (`sn`),
  KEY `userid` (`userid`),
  CONSTRAINT `userinfo_ibfk_1` FOREIGN KEY (`userid`) REFERENCES `user` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
) 


CREATE TABLE `userinfo` (
  `sn` int(4) NOT NULL AUTO_INCREMENT,
  `userid` int(4) NOT NULL,
  `info` varchar(20) DEFAULT NULL,
  PRIMARY KEY (`sn`),
  KEY `userid` (`userid`),
  CONSTRAINT `userinfo_ibfk_1` FOREIGN KEY (`userid`) REFERENCES `user` (`snum`) ON DELETE CASCADE ON UPDATE CASCADE
) 




INSERT INTO `user` (`id`,snum ,`sex`)
  VALUES ('1',1, 'f'),  ('2',2, 'm'), ('3',3, 'f');




INSERT INTO `userinfo` (`sn`,`userid`,`info`)
  VALUES  ('1', '1', '2005054dsf'),
              ('2', '1', 'fdsfewfdsfds'),
              ('3', '1', 'gdsgergergrtre'),
              ('4', '2', 'et34t5435435werwe'),
              ('5', '2', '435rtgtrhfghfg'),
             ('6', '2', 'ret345tr4345'),
            ('7', '3', 'fgbdfvbcbfdgr'),
             ('8', '3', '45r2343234were'),
             ('9', '3', 'wfyhtyjtyjyjy');


------------------------------------------------------------------------
游标：用来遍历
函数：一般都采用了存储过程替代了




第二十四章  使用游标

    MySQL5添加了对游标的支持

    只能用于存储过程

    由前几章可知，mysql检索操作返回一组称为结果集的行。都与mysql语句匹配的行（0行或多行），使用简单的SELECT语句，没有办法得到第一行、下一行或前10行，也不存在每次行地处理所有行的简单方法（相对于成批处理他们）

    有时，需要在检索出来的行中前进或后退一行或多行。这就是使用游标的原因。游标（cursor）是一个存储在MYSQL服务器上的数据库查询，它不是一条SELECT语句，而是被该语句检索出来的结果集。在存储了游标之后，应用程序可以根据需要滚动或浏览其中的数据。

    游标主要用于交互式应用，其中用户需要滚动屏幕上的数据，并对数据进行浏览或做出更改。

    使用游标

        使用游标涉及几个明确的步骤：

            1 在能够使用游标前，必须声明（定义）它，这个过程实际上没有检索数据，它只是定义要使用的SELECT语句

            2 一旦声明后，必须打开游标以供使用。这个过程用钱吗定义的SELECT语句吧数据实际检索出来

            3 对于填有数据的游标，根据需要取出（检索）的各行

            4 在接受游标使用时，必须关闭它 如果不明确关闭游标，MySQL将会在到达END语句时自动关闭它

    创建游标

        游标可用DECLARE 语句创建。 DECLARE命名游标，并定义相应的SELECT语句。根据需要选择带有WHERE和其他子句。如：下面第一名为ordernumbers的游标，使用了检索所有订单的SELECT语句

            CREATE PROCEDURE processorders()

            BEGIN

            DECLARE ordernumbers CURSOR

            FOR

            SELECT order_num FROM orders ;

            END;

            存储过程处理完成后，游标就消失，因为它局限于存储过程

    打开和关闭游标

            CREATE PROCEDURE processorders()

            BEGIN

            DECLAREordernumbers CURSOR

            FOR

            SELECT order_num FROM orders ;

            Open ordernumbers ;

            Close ordernumbers ;  //CLOSE释放游标使用的所有内部内存和资源，因此，每个游标不需要时都应该关闭

            END;

    使用游标数据

        在一个游标被打开后，可以使用FETCH语句分别访问它的每一行。FETCH指定检索什么数据（所需的要列），检索出来的数据存储在什么地方。它还向前移动游标中的内部行指针，使下一条FETCH语句检索下一行，相当于PHP中的each()函数

循环检索数据，从第一行到最后一行

            CREATE PROCEDURE processorders()

            BEGIN

            -- 声明局部变量

            DECLARE done BOOLEAN DEFAULT 0;

            DECLARE o INT;

 

            DECLAREordernumbers CURSOR

            FOR

            SELECT order_num FROM orders ;

            -- 当SQLSTATE为02000时设置done值为1

            DECLARE CONTINUE HANDLER FOR SQLSTATE '02000' SET done=1;

            --打开游标

            Open ordernumbers ;

            -- 开始循环

            REPEAT

            -- 把当前行的值赋给声明的局部变量o中

            FETCH ordernumbers INTO o;

            -- 当done为真时停止循环

            UNTIL done END REPEAT;

            --关闭游标

            Close ordernumbers ;  //CLOSE释放游标使用的所有内部内存和资源，因此，每个游标不需要时都应该关闭

            END;

        语句中定义了CONTINUE HANDLER ,它是在条件出现时被执行的代码。这里，它指出当SQLSTATE '02000'出现时，SET done=1。SQLSTATE '02000'是一个未找到条件，当REPEAT没有更多的行供循环时，出现这个条件。

    DECLARE 语句次序  用DECLARE语句定义局部变量必须在定义任意游标或句柄之前定义，而句柄必须在游标之后定义。不遵守此规则就会出错

重复和循环   除这里使用REPEAT语句外，MySQL还支持循环语句，它可用来重复执行代码，直到使用LEAVE语句手动退出为止。通常REPEAT语句的语法使它更适合于对游标进行的循环。

为了把这些内容组织起来，这次吧取出的数据进行某种实际的处理

        CREATE PROCEDURE processorders()

        BEGIN

        -- 声明局部变量

        DECLARE done BOOLEAN DEFAULT 0;

        DECLARE o INT;

        DECLARE t DECIMAL(8,2)

 

        DECLAREordernumbers CURSOR

        FOR

        SELECT order_num FROM orders ;

        -- 当SQLSTATE为02000时设置done值为1

        DECLARE CONTINUE HANDLER FOR SQLSTATE '02000' SET done=1;

        -- 创建一个ordertotals的表

        CREATE TABLE IF NOT EXISTS ordertotals( order_num INT , total DECIMAL(8,2))

        --打开游标

        Open ordernumbers ;

        -- 开始循环

        REPEAT

        -- 把当前行的值赋给声明的局部变量o中

        FETCH ordernumbers INTO o;

        -- 用上文讲到的ordertotal存储过程并传入参数，返回营业税计算后的合计传给t变量

        CALL ordertotal(o , 1 ,t)

        -- 把订单号和合计插入到新建的ordertotals表中

        INSERT INTO ordertotals(order_num, total) VALUES(o , t);

        -- 当done为真时停止循环

        UNTIL done END REPEAT;

        --关闭游标

        Close ordernumbers ;  //CLOSE释放游标使用的所有内部内存和资源，因此，每个游标不需要时都应该关闭

        END;

        最后SELECT * FROM ordertotals就能查看结果了