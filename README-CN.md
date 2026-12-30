# wang-xml

[English](README.md) | 简体中文

有界 XML 1.0 子集，不访问网络/文件，不展开外部实体。Parse 返回 Ok/Root/Error，失败 Root 为空。UTF-8、XML 换行规范化、可选初始 BOM 和精确 XML 1.0 声明（单/双引号，双引号可附 encoding="UTF-8"）。ASCII 名称≤256字符、有引号属性、五种预定义及合法数值 Unicode 实体（引用≤16字符）、注释、纯元素或纯文本 DOM。拒绝 DTD/外部实体、任意 PI、CDATA、命名空间、未知实体、重复属性、非法字符/名称、非空白混合文本、尾随及错误注释/引号；原始属性 tab/换行拒绝（数值实体保留）。叶子文本规范化换行后精确保留；子元素周围格式空白丢弃。输入/输出1MiB UTF-8、32层、4096节点、64属性/节点。FindChildIndex 避免复制，FindChild 返回有界独立所有权子树（名称/文本/属性1MiB，同层/节点限制）或空节点。SerializeChecked 返回 Ok/Text/Error，验证结构转义及限制；Serialize 失败为空。不声称完整 XML/XSD/命名空间/XPath/混合内容。

消费者依赖及 import 使用 XmlCodec，发行包名保持不变。main 0.2.0，旧标签不变；实际 CWANG=0 19f26890 严格 root/test、4/4 VM，无新增原生证明。
