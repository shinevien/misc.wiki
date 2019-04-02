FYI from answer: https://stackoverflow.com/questions/54035090/behaviour-of-forkjoinpool-in-completablefuture-supplyasync



ForkJoinPool uses daemon threads that does not prevent JVM from exiting. On the other hand the threads in the ExecutorService created by Executors are non-daemon threads, hence it keeps JVM from exiting until you explicitly shutdown the thread pool.

Also notice that in your example you need to shutdown the pool at the end in order to terminate the JVM.
```
executorService.shutdown();
```
So, one solution would be to keep the main thread waiting for few seconds until your computation is completed like so,
```
Thread.sleep(4000);
```

