### Example类注释插件的使用

* generator.xml配置：

        <!-- 插件 ：Example注释 -->
        <plugin type="cn.net.aiyuanma.mybatis.generator.plugins.ExampleCommentPlugin">
            <property name="author" value="rendj"/>
            <property name="project" value="ren"/>
        </plugin>

* 代码生成效果：

        /**
         * @project: ren
         * @description: dept
         * @author: rendj
         * @date: 2018-07-12 17:20:56
         * @version: v1.0
         */
        public class DeptExample {
            /**
             * 排序字段
             */
            protected String orderByClause;
        
            /**
             * 去重复
             */
            protected boolean distinct;

        ......
