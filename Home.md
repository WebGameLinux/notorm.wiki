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
