本文档仅展示对官方文档有疑问或者有感触的地方
-version-1- first-Django-app part 1-4

1. Interger 和 Bigint的区别
区别在于存储范围的不同，interger为32位，gigint为64位

2. 在连接数据库时遇见报错问题，在上一项目并未出现
使用pymysql修复

3.使用 python manage.py sqlmigrate polls 0001 能输出MYsql指令

4.CREATE INDEX "polls_choice_question_id_c5b4b260" ON "polls_choice" 创建索引中的id_c5b4b260是什么？
id_c5b4b260 为哈希值 为索引提供唯一性

5. def __str__(self):
        return self.question_text
   为什么用__str__()用于给DJango一个默认值 在显示str时可以显示文本内容

6.q.choice_set 反向关联,为同一个问题生成选项

7.!!!！重要思想!!!!
为什么我们使用辅助函数 get_object_or_404() 而不是自己捕获 ObjectDoesNotExist 异常呢？还有，为什么模型 API 不直接抛出 ObjectDoesNotExist 而是抛出 Http404 呢？

因为这样做会增加模型层和视图层的耦合性。指导 Django 设计的最重要的思想之一就是要保证松散耦合。一些受控的耦合将会被包含在 django.shortcuts 模块中。

对于耦合的理解:
(1) models 抛出异常时表示的是数据查询业务的异常，不涉及views也就是http协议相关的异常。如果直接用会导致非必要的耦合。
(2)使用get_object_or_404() 函数实现受控耦合，从而减少非必要耦合

8.F（） 表达式直接进行数据库操作，减少并发问题

-version-2- first-Django-app part 4-5

1.class IndexView(generic.ListView):
    template_name = "polls/index.html"
    context_object_name = "latest_question_list"

    def get_queryset(self):
        """Return the last five published questions."""
        return Question.objects.order_by("-pub_date")[:5]

此段代码中定义context_object_name = "latest_question_list"是为了给Django提供上下文变量名

2.Question.objects.filter(pub_date__lte=timezone.now()).order_by("-pub_date")[:5]
此代码中的pub_date__lte为ORM中内置的查询条件，可作为判断语句使用

-version-finall- first-Django-app part 4-8

