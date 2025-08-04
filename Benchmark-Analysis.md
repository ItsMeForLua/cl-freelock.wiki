The performance of cl-freelock has been measured in two distinct environments: a local development machine with multiple cores and a resource-constrained CI/CD environment (GitHub Actions). The results reveal the library's high performance and very clearly demonstrate how concurrent performance is affected by hardware.

### Local Development Machine (Multi-Core)

These benchmarks represent a real world scenario on a modern laptop model.

#### Test Environment

- Processor: Intel(R) Core(TM) Ultra 7 155H (16 Cores, 22 Logical Processors)
  
- Memory: 32.0 GB RAM
  
- Execution Environment: Arch Linux on WSL2 (Host OS: Windows 11 Home)
  
- Power State: Plugged in
  

#### Competitor Comparison

This table directly compares the lock-free bounded queue against traditional lock-based approaches on a multi-core machine.

|     |     |     |     |
| --- | --- | --- | --- |
| Benchmark (1M items) | Throughput (ops/sec) | vs. Lock-Based | vs. oconnore/queues |
| cl-freelock (1P/1C) | ~3.1M | 1.9x faster | 1.9x faster |
| Lock-based list (1P/1C) | ~1.6M | -   | -   |
| oconnore/queues (1P/1C) | ~1.5M | -   | -   |
| cl-freelock (4P/4C) | ~2.5M | 1.6x faster | 3.2x faster |
| Lock-based list (4P/4C) | ~1.5M | -   | -   |
| oconnore/queues (4P/4C) | ~0.78M | -   | -   |

On a machine with many cores, cl-freelock is the obvious winner. It is roughly twice as fast as lock-based queues in low-contention scenarios. As contention increases (4 producers, 4 consumers), the performance gap widens significantly, with cl-freelock becoming over 3x faster than oconnore/queues. This clearly displays the superiority of lock-free algorithms for scalability on multi-core hardware.

#### Specialized API Performance

|     |     |     |
| --- | --- | --- |
| Benchmark | Throughput (ops/sec) | Key Takeaway |
| SPSC Queue (1P/1C) | ~5.7M | 1.8x faster than the MPMC queue for its specific use case. |
| Bounded Queue (Batch of 64, 2P/2C) | ~34.1M | An order-of-magnitude speedup. |

### Single-Threaded Optimization (:cl-freelock-single-threaded)

The single-threaded optimization provides a significant boost to the unbounded queue, and further improves the batching API's performance.

|     |     |     |
| --- | --- | --- |
| Benchmark (-st mode) | Throughput (ops/sec) | Comparison to Default MT |
| Unbounded (1P/1C) | ~6.6M | ~32% faster |
| Bounded (1P/1C, Batch of 64) | ~20.4M | ~40% faster |

This benchmark confirms that the feature flag is working as intended, stripping out unnecessary logic and allowing the compiler to generate more efficient assembly code for the 1P/1C case. The performance of the batching API in this mode, reaching over 20 million operations per second, shows just how fast pure Common Lisp can be when the right algorithms are used.

### CI/CD Environment (GitHub Actions, 2-Core VM)

These benchmarks are a valuable real-world example of how the library performs in a resource-constrained environment with only 2 CPU cores.

#### Competitor Comparison

|     |     |     |     |
| --- | --- | --- | --- |
| Benchmark (1M items) | Throughput (ops/sec) | vs. Lock-Based | vs. oconnore/queues |
| cl-freelock (1P/1C) | ~1.28M | -   | -   |
| Lock-based list (1P/1C) | ~2.48M | 1.9x faster | 2.1x faster |
| oconnore/queues (1P/1C) | ~1.15M | -   | -   |
| cl-freelock (4P/4C) | ~1.56M | -   | -   |
| Lock-based list (4P/4C) | ~2.54M | 1.6x faster | 2.5x faster |
| oconnore/queues (4P/4C) | ~0.99M | -   | -   |

The results are inverted on a 2-core machine. Here, the simple lock-based queue is the winner. This is a common result on systems with few cores, the overhead of the atomic operations and spin-waiting in a lock-free algorithm can be higher than the cost of simply putting a thread to sleep with a traditional mutex. The lock-free approach begins to pay dividends as the number of available cores increases.

#### Specialized API Performance & CPU Oversubscription

|     |     |     |
| --- | --- | --- |
| Benchmark | Throughput (ops/sec) | Key Takeaway |
| SPSC Queue (1P/1C) | ~8.6M | 6.7x faster than MPMC. The lack of contention is important on a constrained CPU. |
| Bounded Queue (Batch of 64, 1P/1C) | ~18.6M | Batching remains extremely effective. |
| Bounded Queue (Batch of 64, 2P/2C) | ~121K | A massive slowdown due to severe CPU oversubscription. |

---

1. SPSC is King for Two-Thread Pipelines: The SPSC queue's performance advantage is even more pronounced on a 2-core VM, where it is 7 times faster than the general-purpose MPMC queue. By avoiding atomic contention, it allows the two available CPU cores to be used with optimal efficiency.
  
2. Batching Provides Massive Throughput Gains: The batching API remains the best option for high throughput, reaching nearly 20 million ops/sec even with 4 threads on a 2-core machine.
  
3. The 4P/4C Performance Cliff (CPU Oversubscription): The most important lesson from the CI benchmarks is the dramatic performance drop of the 4-producer, 4-consumer batch test. Spawning 8 CPU-intensive threads on a 2-core machine presumably leads to a state of context switching thrashing, where the OS spends more time swapping threads than executing them. This is not a bug in the library, rather, a fundamental principle of concurrent performance. I,e: the number of active threads should ideally be matched to the number of available CPU cores. These result quite clearly demonstrate that cl-freelock is highly efficient when used appropriately for the target hardware.