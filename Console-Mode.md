# Console Mode

The monitoring service is a Java program (`uptimesentry.jar` in the installation folder). You can also run it without the desktop window. This needs **Java 21** or later, or the Java runtime bundled in the installation folder (`jre/bin/java.exe`).

## Interactive menu

```bash
java -jar uptimesentry.jar
```

```
1. Add new target to monitor
2. List all monitored targets
3. Run a check on all targets
4. Auto checks          (start, stop, set the interval)
5. View monitoring history
6. Remove a target
7. Edit a target
0. Exit application
```

## API only

```bash
java -jar uptimesentry.jar --api
```

Starts the monitoring service and the [[REST API]] on port 8765 with no window. This is what the desktop window starts in the background. You can open the window later and it uses the running service.

## Notes

- The service reads and writes its files (`targets.json`, `history.jsonl`, …) in the **current folder**. Start it from the folder whose data you want to use.
- Only one service can use port 8765 at a time.
