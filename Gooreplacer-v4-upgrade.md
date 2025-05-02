Gooreplacer 升级到 v4 版本后，之前的规则不在支持，v4 支持了 manifest v3 接口，性能理论上比之前更好。

老的规则也没有删除，在插件的 [localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) 中，用户可以在打开 options 配置页后，在 console 中查看、下载。
<img width="748" alt="image" src="https://github.com/user-attachments/assets/7c5a89d8-d4c8-4228-a4a2-4620add01fa3" />

理论上老的规则可以较简单的迁移过来，如果有迁移的问题，欢迎去 [Q & A](https://github.com/jiacai2050/my-works/discussions/categories/q-a) 模块提问，我会尽力帮助大家。

> [!TIP]
> 新版本规则采用[纯文本格式](https://liujiacai.net/gooreplacer/rules)，这样一是开发方面，二是便于保存、备份，细心的用户可能会发现 v3 版本中的规则在 localStorage 中是经过一定编码的，这就导致迁移时不是很方便。