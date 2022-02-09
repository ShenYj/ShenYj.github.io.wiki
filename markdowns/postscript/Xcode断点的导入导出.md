# Xcode断点的导入导出

## 导出断点

- `br write -f 路径`

    [{"Breakpoint":{"BKPTOptions":{"AutoContinue":false,"ConditionText":"","EnabledState":true,"IgnoreCount":0,"OneShotState":false},"BKPTResolver":{"Options":{"Column":0,"Exact":false,"FileName":"/Users/shenyj/Desktop/SPMDemo/SPMDemo/ViewController.swift","Inlines":true,"LineNumber":57,"Offset":0,"SkipPrologue":true},"Type":"FileAndLine"},"Hardware":false,"SearchFilter":{"Options":{},"Type":"Unconstrained"}}},{"Breakpoint":{"BKPTOptions":{"AutoContinue":false,"ConditionText":"","EnabledState":true,"IgnoreCount":0,"OneShotState":false},"BKPTResolver":{"Options":{"Column":0,"Exact":false,"FileName":"/Users/shenyj/Desktop/SPMDemo/SPMDemo/ViewController.swift","Inlines":true,"LineNumber":64,"Offset":0,"SkipPrologue":true},"Type":"FileAndLine"},"Hardware":false,"SearchFilter":{"Options":{},"Type":"Unconstrained"}}},{"Breakpoint":{"BKPTOptions":{"AutoContinue":false,"ConditionText":"","EnabledState":true,"IgnoreCount":0,"OneShotState":false},"BKPTResolver":{"Options":{"Column":0,"Exact":false,"FileName":"/Users/shenyj/Desktop/SPMDemo/SPMDemo/ViewController.swift","Inlines":true,"LineNumber":66,"Offset":0,"SkipPrologue":true},"Type":"FileAndLine"},"Hardware":false,"SearchFilter":{"Options":{},"Type":"Unconstrained"}}}]

## 读取断点配置

1. `br read -f 路径` 读取后，默认是未启用的状态，还需要启用断点
2. `br list temp` 将读取的全部断点设置为一组，名称是temp
3. `br enable temp` 启用 temp 这一组断点
