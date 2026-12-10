# Zadanie 10

## 1. Utwardzenie backendu i usługi log

Pierwsza próba (sam `securityContext`):

```text
PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker> kubectl get pods -l app=backend
>>
NAME                       READY   STATUS             RESTARTS      AGE
backend-5c85d4d69d-j5mrl   1/1     Running            2 (14m ago)   14m
backend-5c85d4d69d-jcbw4   1/1     Running            2 (14m ago)   14m
backend-5f74fdb8bf-ptz9t   0/1     CrashLoopBackOff   4 (60s ago)   2m31s
```

Błąd nowego Poda:

```text
PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker> kubectl logs backend-5f74fdb8bf-ptz9t --previous
[2026-12-10 13:33:27 +0000] [1] [INFO] Starting gunicorn 26.2.0
[2026-12-10 13:33:27 +0000] [1] [INFO] Listening at: http://0.0.0.0:5000 (1)
[2026-12-10 13:33:27 +0000] [1] [INFO] Using worker: sync
[2026-12-10 13:33:27 +0000] [1] [ERROR] Unhandled exception in main loop
Traceback (most recent call last):
  File "/usr/local/lib/python3.12/site-packages/gunicorn/arbiter.py", line 248, in run
    self.manage_workers()
  File "/usr/local/lib/python3.12/site-packages/gunicorn/arbiter.py", line 701, in manage_workers
    self.spawn_workers()
  File "/usr/local/lib/python3.12/site-packages/gunicorn/arbiter.py", line 788, in spawn_workers
    self.spawn_worker()
  File "/usr/local/lib/python3.12/site-packages/gunicorn/arbiter.py", line 729, in spawn_worker
    worker = self.worker_class(self.worker_age, self.pid, self.LISTENERS,
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/local/lib/python3.12/site-packages/gunicorn/workers/base.py", line 66, in __init__
    self.tmp = WorkerTmp(cfg)
               ^^^^^^^^^^^^^^
  File "/usr/local/lib/python3.12/site-packages/gunicorn/workers/workertmp.py", line 23, in __init__
    fd, name = tempfile.mkstemp(prefix="wgunicorn-", dir=fdir)
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/local/lib/python3.12/tempfile.py", line 404, in mkstemp
    prefix, suffix, dir, output_type = _sanitize_params(prefix, suffix, dir)
                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/local/lib/python3.12/tempfile.py", line 127, in _sanitize_params
    dir = gettempdir()
          ^^^^^^^^^^^^
  File "/usr/local/lib/python3.12/tempfile.py", line 369, in gettempdir
    return _os.fsdecode(_gettempdir())
                        ^^^^^^^^^^^^^
  File "/usr/local/lib/python3.12/tempfile.py", line 362, in _gettempdir
    tempdir = _get_default_tempdir()
              ^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/local/lib/python3.12/tempfile.py", line 224, in _get_default_tempdir
    raise FileNotFoundError(_errno.ENOENT,
FileNotFoundError: [Errno 2] No usable temporary directory found in ['/tmp', '/var/tmp', '/usr/tmp', '/app']
```

Po dodaniu `/tmp`:

```text
PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker> kubectl exec deploy/backend -- id
>>
uid=999(appuser) gid=999(appuser) groups=999(appuser)
PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker> kubectl exec deploy/backend -- touch /etc/test
>>
touch: cannot touch '/etc/test': Read-only file system
command terminated with exit code 1
PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker> kubectl exec deploy/backend -- touch /tmp/test
>>
PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker> kubectl exec deploy/backend -- grep CapEff /proc/1/status
>>
CapEff: 0000000000000000
PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker> kubectl exec deploy/log -- touch /app/test
>>
touch: cannot touch '/app/test': Read-only file system
command terminated with exit code 1
```

`read_only` → `readOnlyRootFilesystem`, `cap_drop` → `capabilities.drop`, `no-new-privileges` → `allowPrivilegeEscalation: false`, `tmpfs` → `emptyDir`. Strona działała, bo stare Pody zostają, dopóki nowy nie jest gotowy. `CapEff` z samymi zerami oznacza brak uprawnień jądra.

## 2. Dane w emptyDir i cache

```text
PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker> Test-Hash
{"found":false}
PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker> kubectl exec deploy/db -- psql -U breach -d breachdb -c "INSERT INTO leaked_hashes VALUES ('$h');"
>>
INSERT 0 1
PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker> kubectl exec deploy/redis -- redis-cli DEL $h
>>
1
PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker>
PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker> Test-Hash
{"found":true}
PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker> kubectl delete pod -l app=db
>>
pod "db-54944f8788-f7s5k" deleted from default namespace
PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker> kubectl get pods -l app=db
NAME                  READY   STATUS    RESTARTS   AGE
db-54944f8788-6nxpl   1/1     Running   0          6s
PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker> Test-Hash
{"found":true}
PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker> kubectl exec deploy/db -- psql -U breach -d breachdb -c "SELECT count(*) FROM leaked_hashes;"
>>
 count
-------
    89
(1 row)

PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker> kubectl logs -l app=backend --prefix --tail 5
>>
[pod/backend-7597bd7d76-jgr9k/backend] W bazie jest 89 hashy
[pod/backend-7597bd7d76-jgr9k/backend] W bazie jest 89 hashy
[pod/backend-7597bd7d76-jgr9k/backend] check: hash=bc454... cache=miss
[pod/backend-7597bd7d76-jgr9k/backend] check: hash=bc454... cache=miss
[pod/backend-7597bd7d76-jgr9k/backend] check: hash=bc454... cache=hit
[pod/backend-7597bd7d76-mqpm6/backend] [2026-12-10 13:39:51 +0000] [1] [INFO] Using worker: sync
[pod/backend-7597bd7d76-mqpm6/backend] [2026-12-10 13:39:51 +0000] [7] [INFO] Booting worker with pid: 7
[pod/backend-7597bd7d76-mqpm6/backend] [2026-12-10 13:39:51 +0000] [8] [INFO] Booting worker with pid: 8
[pod/backend-7597bd7d76-mqpm6/backend] W bazie jest 89 hashy
[pod/backend-7597bd7d76-mqpm6/backend] W bazie jest 89 hashy
PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker> kubectl exec deploy/redis -- redis-cli DEL $h
>>
1
PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker> Test-Hash
>>
{"found":false}
PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker> kubectl logs -l app=backend --prefix --tail 5
>>
[pod/backend-7597bd7d76-jgr9k/backend] W bazie jest 89 hashy
[pod/backend-7597bd7d76-jgr9k/backend] W bazie jest 89 hashy
[pod/backend-7597bd7d76-jgr9k/backend] check: hash=bc454... cache=miss
[pod/backend-7597bd7d76-jgr9k/backend] check: hash=bc454... cache=miss
[pod/backend-7597bd7d76-jgr9k/backend] check: hash=bc454... cache=hit
[pod/backend-7597bd7d76-mqpm6/backend] [2026-12-10 13:39:51 +0000] [7] [INFO] Booting worker with pid: 7
[pod/backend-7597bd7d76-mqpm6/backend] [2026-12-10 13:39:51 +0000] [8] [INFO] Booting worker with pid: 8
[pod/backend-7597bd7d76-mqpm6/backend] W bazie jest 89 hashy
[pod/backend-7597bd7d76-mqpm6/backend] W bazie jest 89 hashy
[pod/backend-7597bd7d76-mqpm6/backend] check: hash=bc454... cache=miss
```

`true` pochodziło z cache w Redisie. Dane bazy zniknęły razem z `emptyDir`. Pusta baza uruchomiła `init.sql` od nowa. W Compose `pgdata` przetrwałby down i up.

## 3. Skalowanie i awaria usługi log

DNS przy trzech replikach:

```text
PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker> kubectl exec deploy/frontend -- nslookup backend
>>
Server:         10.96.0.10
Address:        10.96.0.10:53

** server can't find backend.cluster.local: NXDOMAIN

** server can't find backend.svc.cluster.local: NXDOMAIN

** server can't find backend.svc.cluster.local: NXDOMAIN

** server can't find backend.cluster.local: NXDOMAIN

Name:   backend.default.svc.cluster.local
Address: 10.107.61.123

command terminated with exit code 1
```

Rozkład ruchu:

```text
PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker> kubectl logs -l app=backend --prefix --tail 5
>>
[pod/backend-7597bd7d76-jgr9k/backend] check: hash=bc454... cache=hit
[pod/backend-7597bd7d76-jgr9k/backend] check: hash=bc454... cache=hit
[pod/backend-7597bd7d76-jgr9k/backend] check: hash=bc454... cache=hit
[pod/backend-7597bd7d76-jgr9k/backend] check: hash=bc454... cache=hit
[pod/backend-7597bd7d76-jgr9k/backend] check: hash=bc454... cache=hit
[pod/backend-7597bd7d76-mqpm6/backend] W bazie jest 89 hashy
[pod/backend-7597bd7d76-mqpm6/backend] check: hash=bc454... cache=miss
[pod/backend-7597bd7d76-mqpm6/backend] check: hash=bc454... cache=hit
[pod/backend-7597bd7d76-mqpm6/backend] check: hash=bc454... cache=hit
[pod/backend-7597bd7d76-mqpm6/backend] check: hash=bc454... cache=hit
[pod/backend-7597bd7d76-v5pw2/backend] W bazie jest 89 hashy
[pod/backend-7597bd7d76-v5pw2/backend] W bazie jest 89 hashy
[pod/backend-7597bd7d76-v5pw2/backend] check: hash=bc454... cache=hit
[pod/backend-7597bd7d76-v5pw2/backend] check: hash=bc454... cache=hit
[pod/backend-7597bd7d76-v5pw2/backend] check: hash=bc454... cache=hit
```

Po `kubectl apply`:

```text
PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker> kubectl get pods -l app=backend
>>
NAME                       READY   STATUS    RESTARTS   AGE
backend-7597bd7d76-jgr9k   1/1     Running   0          6m56s
backend-7597bd7d76-mqpm6   1/1     Running   0          6m58s
```

Usługa log zatrzymana:

```text
PS C:\studia\sem3\wirtualizzcje\lab\lab10\breach-checker> "{`"hash`":`"$h`"}" | curl.exe -s -w " czas: %{time_total}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
>>
{"found":false}
 czas: 0.016136s
```

`nslookup` daje jeden adres (Service), a w Compose byłyby trzy. nginx zna tylko Service, więc nie wymaga restartu. `apply` przywrócił 2 repliki, bo źródłem prawdy jest plik. Nazwa `log` zostaje w DNS, więc błąd wraca od razu. W Compose nazwa znika i trwa to dłużej.
