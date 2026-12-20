![Hydra9: a self-healing web server in C++ on Linux](docs/hydra9.png)

# Hydra9

A self-healing, multi-process web server in C++, built on raw Linux system calls. No frameworks and no networking libraries.

It's the first piece of a load-balancing system I'm building from scratch to learn how the stuff under web apps really works.

Why the name: the Hydra of myth had nine heads, and when one was cut off, another grew back. Kill one of this server's workers and the master grows a new one right away.

## How it works

```
                 clients
                    |
             [ listening socket ]     one socket, shared by every worker
           /     |       |     \
     worker1  worker2  worker3  worker4    the heads: each runs its own epoll loop
           \     |       |     /
               [ master ]             watches its workers and stop signals
```

- **The master** opens one listening socket, forks the workers, then only watches them. It never touches a client.
- **Each worker** runs its own non-blocking `epoll` event loop and serves clients. All workers share the listening socket, and the kernel hands each new connection to whichever worker accepts first.
- **Self-healing:** the master watches every worker through a `pidfd` and the stop signals through a `signalfd`, all in one `epoll` loop. If a worker dies, the master collects it and forks a replacement right away.
- **Clean shutdown:** on SIGTERM or Ctrl+C, the master tells every worker to stop, waits for each one, then exits. No zombie processes are left behind.
- **Rate limiting:** a token bucket answers `429 Too Many Requests` with `Retry-After`.
- **Slow clients:** requests that arrive in pieces are buffered until they're complete, and clients that stay quiet for 10 seconds are dropped.

## Run it

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build
./build/epoll_server 8001 hydra9 4      # port, name, number of workers
```

Then from another terminal:

```bash
curl http://localhost:8001
```

Cut off a head and watch it grow back:

```bash
pgrep -f epoll_server        # the lowest pid is the master
kill -9 <a worker's pid>
pgrep -f epoll_server        # still 4 workers, one with a new pid
```

Linux only (5.9 or newer): it uses `epoll`, `signalfd`, `pidfd_open` and `close_range`. Debug builds turn on AddressSanitizer and UndefinedBehaviorSanitizer.

## Five ways to build a server

I built the server five times. Each version fixes the problem the one before it hit. The git history has every step.

| Design | Problem it ran into |
|---|---|
| One client at a time | One slow client blocks everyone |
| A process per client (`fork`) | Each process costs megabytes, and every child got its own copy of the rate limiter |
| A thread per client | Thousands of threads, each with its own stack |
| A pool of 4 threads | 4 silent clients froze all 4 threads |
| `epoll` event loop | One thread holds thousands of connections. This became Hydra9's worker |

## Measured so far

Local tests on my laptop:

- 3,000 idle connections held at once by one worker, using 16 MB of memory.
- Accepting 3,000 connections went from about 2 minutes to 0.07 seconds, after raising the listen backlog to `SOMAXCONN` and accepting in a loop until the queue was empty.
- With 4 workers, 200 connections split 68 / 43 / 48 / 41, so the split is uneven. And each worker kept its own rate limit, so 14 to 20 requests got through a limit of 5. Both are being fixed (see below).

## Bugs worth remembering

- **The master hung waiting on a healthy worker.** Forked workers inherited copies of a dead worker's `pidfd`, so the kernel never released it. It stayed on the watch list, and its fd number got reused for the replacement. Fixed with `EPOLL_CTL_DEL` and `close_range` in each child.
- **2 minutes to accept 3,000 connections.** The listen backlog was 10, and only one connection was accepted per wake-up.
- **A hung-up client spun the CPU.** A closed socket stays "ready" forever. Fixed by dropping the client when `read` returns 0.
- **`pidfd_open` wouldn't link.** The glibc 2.39 header is missing `extern "C"`.

## Also in here

- **Three rate limiters** (`rate-limiter/`): token bucket, fixed window and sliding window.

## Building now

- Shared load counters in `mmap` shared memory with `std::atomic`, so busy workers step back and traffic spreads evenly.
- One shared rate limiter for all workers, in the same shared memory.
- Hung-head detection: each worker writes a heartbeat to shared memory, and the master replaces any worker that stops beating, not just ones that exit.
- A self-sizing pool: the master checks load every second and grows or drains workers to match.
- A chaos test: kill workers at random under load and count how many requests fail.
- Benchmarks comparing all five designs.

## Then

- A load balancer in front of several Hydra9 servers, with health checks and least-busy routing.
- An LRU cache with expiring entries, and consistent hashing.
- A key-value store that doesn't lose data if it crashes mid-write.
- Replication with leader election (Raft).
- Run it on a real server instead of my laptop.
