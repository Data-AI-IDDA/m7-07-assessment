\# Capacity Plan



\* \*\*Target Load:\*\* Peak 100 requests/minute (1.6 RPS). Average 30 requests/minute (0.5 RPS).

\* \*\*Latency Budget:\*\* p95 < 4 seconds.

\* \*\*Model Size:\*\* \~800 MB (Mounted via persistent volume, \*not\* baked).

\* \*\*Payload Memory Footprint:\*\* Up to 80 MB per study.



\*\*Replica Math:\*\*

Assuming sequential processing per worker, processing 1 image takes \~1.5 seconds. 

1 worker can process \~40 images/minute.

To handle the peak of 100 images/minute with headroom, we need at minimum \*\*3 active replicas\*\*.

Each replica requires 2GB RAM (800MB model + 80MB payload + overhead).

