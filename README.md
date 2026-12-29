# philosophers

42 Bangkok Rank 03 project — a C implementation of the Dining Philosophers concurrency problem using POSIX threads (`pthreads`) and mutexes, free of deadlocks and data races.

## Concurrency Design

- **Thread model:** One `pthread` per philosopher (`src/routine.c`) plus a central monitor loop (`src/stimulation.c`) checking starvation and meal completion.
- **Deadlock prevention:** Odd- and even-numbered philosophers acquire their left/right fork mutexes in opposite order, with a brief initial stagger for even IDs and balanced thinking time when `philo_count` is odd.
- **Synchronization:** Dedicated `pthread_mutex_t` per fork plus a shared `control` mutex protecting timestamps, full/finished flags, and serialized log output.
- **Edge cases:** Handles single-philosopher starvation cleanly and enforces bounded argument validation (`1`–`200` philosophers, millisecond timing checks).

## Layout

| File | Responsibility |
| :--- | :--- |
| `src/parser.c` | CLI argument validation and bounds checking |
| `src/init.c` | Table, philosopher, and fork mutex initialization |
| `src/routine.c` | Philosopher lifecycle (`eat`, `sleep`, `think`) and fork locking |
| `src/stimulation.c` | Thread startup, death/meal monitor loop, and cleanup |
| `src/mode.c` | Safe wrappers around `pthread_*` and `pthread_mutex_*` |
| `src/utils.c` | Millisecond clock and precision sleep helpers |
| `tests/test_philo.sh` | Automated smoke tests and Valgrind checks |

## Build & Test

```bash
make        # build ./philo
make test   # run arg validation, 1-philo death, finite-meal, and Valgrind checks
make clean  # remove build/
make fclean # remove build/ and philo
```

## Usage

```bash
./philo <number_of_philosophers> <time_to_die> <time_to_eat> <time_to_sleep> [number_of_times_each_philosopher_must_eat]

# Example: 5 philosophers, die after 800ms, eat 200ms, sleep 200ms, stop after 7 meals each
./philo 5 800 200 200 7
```
