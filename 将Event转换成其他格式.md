## 首先写一个转换类  
**简单example,为简单起见,暂不考虑转义字符**  

```java  
    public static class RedisParseEvent {
        public String parse(Event event) {
            if (event instanceof PreFullSyncEvent) {
                return "flushall";
            } else if (event instanceof KeyValuePair<?>) {
                KeyValuePair<?> kv = (KeyValuePair<?>) event;
                convert KV to target commands...
            } else if (event instanceof SetCommand) {
                SetCommand cmd = (SetCommand) event;
                return "set " + cmd.getKey() + " " + cmd.getValue();
            } else if (event instanceof SwapDBCommand) {
                SwapDBCommand cmd = (SwapDBCommand) event;
                return "swapdb " + cmd.getSource() + " " + cmd.getTarget();
            } else if (event instanceof SelectCommand) {
                SelectCommand cmd = (SelectCommand) event;
                return "select " + cmd.getIndex();
            } else {
                convert other events to target commands...
            }
        }
    }
```

## 其次在Replicator里应用这个转换类  

```java  
        final RedisParseEvent parser = new RedisParseEvent();
        Replicator r = new RedisReplicator("127.0.0.1", 6379, Configuration.defaultSetting());
        r.addRdbListener(new RdbListener() {
            @Override
            public void preFullSync(Replicator replicator) {
                System.out.println(parser.parse(new PreFullSyncEvent()));
            }
            @Override
            public void handle(Replicator replicator, KeyValuePair<?> kv) {
                System.out.println(parser.parse(kv));
            }

            @Override
            public void postFullSync(Replicator replicator, long checksum) {
                System.out.println(parser.parse(new PostFullSyncEvent(checksum)));
            }
        });
        r.addCommandListener(new CommandListener() {
            @Override
            public void handle(Replicator replicator, Command command) {
                System.out.println(parser.parse(command));
            }
        });
        r.open();
```