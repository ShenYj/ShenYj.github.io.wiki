# SDK开发-类库嵌套

## 此篇文章仅限于`SDK`开发中的嵌套场景汇总, 不包含具体问题的解决方案

简要总结:

```zsh
静态库:
1. framework嵌套framework, 不会被包含, 项目仍需导入被嵌套的framework
2. framework嵌套.a库, 可以, 如果项目也导入了.a库, 会符号表冲突, 处理方案: 加前缀
3. .a嵌套.a, 可以
4. .a嵌套framework, 不会将framework内容link到.a中, 项目仍需导入framework
动态库:
1. framework嵌套.a, 可以, .a的内容会被link到framework中
2. framework嵌套静态framework, 可以, 会将静态的framework内容link到动态framework中
3. framwrokd嵌套动态framework, 不会被包含, 项目仍需导入依赖的framework
```

### 1. `.a`嵌套`.a`

