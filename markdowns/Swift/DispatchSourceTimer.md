# DispatchSourceTimer

`swift`下使用`timer`防止`crash`

- 定义:

```bash
// Timer Suspend 状态记录
private var isSusspended: Bool = true
private lazy var autoLearnTimer: DispatchSourceTimer? = {
        let timer: DispatchSourceTimer = DispatchSource.makeTimerSource(flags: .strict, queue: DispatchQueue.global())
        timer.schedule(deadline: .now(), repeating: requestTimeInterVal)
        timer.setEventHandler { [weak self] in
            self?.loop()
        }
        return timer
    }()
```

- 开始、暂停和销毁

```bash
// MARK: timer 接口
extension ViewController {
    private func startTimer() {
        if isSusspended {
            self.autoLearnTimer?.resume()
        }
        isSusspended = false
    }

    private func stopTimer() {
        if isSusspended {
            return
        }
        isSusspended = true
        DispatchQueue.main.async {
            self.autoLearnTimer?.suspend()
        }
        print("停止定时器")
    }
    private func releaseTimer() {
        if isSusspended {
            self.autoLearnTimer?.resume()
        }
        self.autoLearnTimer?.cancel()
    }
}
```

```bash
deinit {
        releaseTimer()
    }
```
