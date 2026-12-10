# Zadanie 9

## 1. Metryki usługi log

Wynik `wget`:

```
log_attempts_total{found="false"} 3.0
log_attempts_total{found="true"} 2.0
```

Z Grafany:

```
{__name__="log_attempts_total", found="false", instance="log:5001", job="log"} - 3

{__name__="log_attempts_total", found="true", instance="log:5001", job="log"} - 19
```

hash_prefix nie jest etykietą, bo to fragment skrótu hasła (prywatność) i tworzyłby ponad milion szeregów zamiast dwóch. Po przebudowie licznik się zeruje, bo żyje w pamięci procesu.

## 2. Usługa log w pipeline

Uruchomienie workflow: https://github.com/PoniatowskiAleksander/breach-checker/actions/runs/48547429583

Krok „Usługa log zapisała próbę”:

```
Run docker compose logs log | grep "'hash_prefix': '7c4a8'"
time="2026-12-10T12:38:35Z" level=warning msg="The \"GRAFANA_PASSWORD\" variable is not set. Defaulting to a blank string."
log-1  | log: {'time': '2026-12-10T12:38:35+00:00', 'hash_prefix': '7c4a8', 'found': True}
```

Test dymny sprawdza log usługi log, bo backend odpowie poprawnie nawet wtedy, gdy log nie działa. Sama odpowiedź dla użytkownika nie wykryłaby więc awarii.

## 3. Cache - szybko, ale nieaktualnie

```
PS C:\studia\sem3\wirtualizzcje\lab\lab09\breach-checker> Test-Hash
>> 
{
  "found": false
}
 czas: 0.034563s
PS C:\studia\sem3\wirtualizzcje\lab\lab09\breach-checker> docker compose exec db psql -U breach -d breachdb -c "INSERT INTO leaked_hashes VALUES ('$h');"
>> 
INSERT 0 1
PS C:\studia\sem3\wirtualizzcje\lab\lab09\breach-checker> Test-Hash
>> 
{
  "found": false
}
 czas: 0.020042s
PS C:\studia\sem3\wirtualizzcje\lab\lab09\breach-checker> docker compose exec redis redis-cli TTL $h
>> 
(integer) 277
PS C:\studia\sem3\wirtualizzcje\lab\lab09\breach-checker> docker compose exec redis redis-cli DEL $h
>> 
(integer) 1
PS C:\studia\sem3\wirtualizzcje\lab\lab09\breach-checker> 
PS C:\studia\sem3\wirtualizzcje\lab\lab09\breach-checker> Test-Hash
>> 
{
  "found": true
}
 czas: 0.037391s
PS C:\studia\sem3\wirtualizzcje\lab\lab09\breach-checker> docker compose stop redis
>> 
[+] Stopping 1/1
 ✔ Container breach-checker-redis-1  Stopped                                                                                                                                                      0.4s 
PS C:\studia\sem3\wirtualizzcje\lab\lab09\breach-checker> Test-Hash
>> 
{
  "found": true
}
 czas: 4.081619s
PS C:\studia\sem3\wirtualizzcje\lab\lab09\breach-checker> docker compose logs backend --tail 10
backend-1  | check: hash=bc454... cache=hit
backend-1  | 172.22.0.9 - - [10/Dec/2026 12:42:14] "POST /check HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [10/Dec/2026 12:42:18] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [10/Dec/2026 12:42:23] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454... cache=miss
backend-1  | 172.22.0.9 - - [10/Dec/2026 12:42:25] "POST /check HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [10/Dec/2026 12:42:28] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [10/Dec/2026 12:42:34] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454... cache=niedostępny
backend-1  | 172.22.0.9 - - [10/Dec/2026 12:42:37] "POST /check HTTP/1.1" 200 -
PS C:\studia\sem3\wirtualizzcje\lab\lab09\breach-checker> docker compose start redis
>> 
[+] Running 1/1
 ✔ Container breach-checker-redis-1  Started                                                                                                                                                      0.4s 
```

Backend odpowiadał false, choć skrót był w bazie, bo brał stary wynik z cache, który żyje 300 s. Można to naprawić, usuwając klucz przy dodawaniu skrótu do bazy albo skracając TTL. Gdyby w find_cached nie było except redis.RedisError, przy zatrzymanym Redisie każde sprawdzenie kończyłoby się błędem 500.
