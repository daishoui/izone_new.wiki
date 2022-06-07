# Step01 安装依赖
切换到项目根目录，执行下面语句安装依赖：

`pip install -r requirements.txt`

# Step02 执行数据库创建表格

`python manage.py makemigrations`

然后确认迁移：

`python manage.py migrate`

# Step03 运行博客
首先需要创建超级管理员用户：

`python manage.py createsuperuser`

然后运行程序：

`python manage.py runserver`

在浏览器中输入 [http://127.0.0.1:8000/](http://127.0.0.1:8000/) 即可查看项目的运行效果