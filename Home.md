### 简化数据查询 CURD 的类库
>  1 链式调用
    
       <?php
       include "NotORM.php";

       $pdo = new PDO("mysql:dbname=software");

       $db = new NotORM($connection);

       $table = $db->test();

       $id = 1;

       $result = $table->select('*')->where('id',$id);

       echo $result;

>  2 支持主流关系型数据库 
 Mysql,Sqlite,Oracle,MS SQL,PostgreSQL

      
        <?php
        include "dibi.php";

        include "NotORM.php";

        $connection = new DibiConnection(array('database' => 'software'));

        $software = new NotORM($connection);

>  3 支持 php5.3^
  
     推荐使用php5.6

>  4 学习成本低 5-10分钟即可入手开发 [前提有一定的关系型数据库开发基础]
     
     1. 会php5.3以上的语法和有一定的项目基础[没有项目基础也可]
     2. 会sql 基本的sql语句 和 原理
     3. 会调用 pdo类

>  5 更多信息请查看 [notorm 官网](http://www.notorm.com)
  
  1.[api 文档](http://www.notorm.com/#api)

  2.[notorm github 主库](https://github.com/vrana/notorm)

  3.[官网 案例下载 ](http://www.notorm.com/static/osidays2010.zip)
