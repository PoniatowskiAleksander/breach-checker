# TYPE log_attempts_total counter
log_attempts_total{found="false"} 3.0
log_attempts_total{found="true"} 2.0

z grafany:
{__name__="log_attempts_total", found="false", instance="log:5001", job="log"} - 3

{__name__="log_attempts_total", found="true", instance="log:5001", job="log"} - 19

hash_prefix nie jest etykietą, bo to fragment skrótu hasła (prywatność) i tworzyłby ponad milion szeregów zamiast dwóch. Po przebudowie licznik się zeruje, bo żyje w pamięci procesu.