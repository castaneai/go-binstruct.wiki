## proxyが内部で保持するもの

### LoginProxyServer が内部で保持する
- map[WorldServerId]ActualAddr

### WorldProxyServer が内部で保持する
- map[ChannelServerId]ActualAddr

### ChannelProxyServer が内部で保持する

## 異なるサーバー間でやりとりする必要のあるデータ

- ↑にある acutual addr へのmapぐらいかな。