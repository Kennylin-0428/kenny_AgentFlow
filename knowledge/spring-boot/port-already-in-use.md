# Spring Boot Port Already in Use

## Symptoms

Spring Boot 啟動失敗：

```text
Web server failed to start.
Port 9080 was already in use.
```

## Root Cause

指定的 TCP Port 已經被其他 Process 綁定，因此新的 Spring Boot Application 無法啟動。

## Verification

Windows：

```powershell
netstat -ano | findstr :9080
```

取得 PID 後：

```powershell
tasklist | findstr <PID>
```

Linux：

```bash
ss -lntp | grep 9080
```

## Resolution

確認該 Process 是否為舊的 Application。

Windows：

```powershell
taskkill /PID <PID> /F
```

Linux：

```bash
kill <PID>
```

若該 Process 不應停止，則修改 Spring Boot：

```properties
server.port=9081
```

## Validation

重新確認 Port：

```powershell
netstat -ano | findstr :9080
```

或：

```bash
ss -lntp | grep 9080
```

之後重新啟動 Application。

## Notes

在 Production 環境不要直接 kill Process，應先確認服務身份及影響。

## Tags

`spring-boot` `port` `windows` `linux`
