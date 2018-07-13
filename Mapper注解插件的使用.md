### Mapper注解插件的使用

* generator.xml配置：

        <!-- 插件 ：生成的Java模型创建一个@Mapper注解 -->
        <plugin type="cn.net.aiyuanma.mybatis.generator.plugins.MapperPlugin">
            <property name="hasMapperAnnotation" value="true"/>
            <property name="author" value="${generator.author}"/>
            <property name="project" value="${generator.project}"/>
        </plugin>

* 代码生成效果：

        @Mapper
        public interface DeptMapper {
            /**
             * 条件统计
             * 参数:查询条件,null为整张表
             * 返回:查询个数
             */
            int countByExample(DeptExample example);

            ........

        }