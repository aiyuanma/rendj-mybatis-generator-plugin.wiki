### **rendj-mybatis-generator-plugin**
    这是一个基于mybatis-generator代码生成的插件集；

1. 插件的使用

    1.1. Lombok工具插件(LombokPlugin)
    
    **generator.xml配置：**

        <!-- 插件 ：使用Lombok工具 -->
        <plugin type="cn.net.aiyuanma.mybatis.generator.plugins.LombokPlugin">
            <property name="hasLombok" value="true"/>
            <property name="author" value="${generator.author}"/>
            <property name="project" value="${generator.project}"/>
        </plugin>

    **代码生成效果：**

        package com.ren.test.springcloud.model;

        import java.io.Serializable;
        import lombok.AllArgsConstructor;
        import lombok.Data;
        import lombok.NoArgsConstructor;
        import lombok.experimental.Accessors;

        /**
         * @project: ren
         * @description: dept
         * @author: rendj
         * @date: 2018-07-12 17:20:56
         * @version: v1.0
         */
        @Data
        @NoArgsConstructor
        @AllArgsConstructor
        @Accessors(chain=true)
        public class Dept implements Serializable {
            /**
             * dept.id (ID组件)
             */
            private String id;

            /**
             * dept.nm (部门名称)
             */
            private String nm;

            /**
             * dept.db_nm (数据库名)
             */
            private String dbNm;

            private static final long serialVersionUID = 1L;
        }