# Keypoint
- libtask
  - 比線程更小的線程, 但卻不是線程, 所以不需要 thread context switch 的 overhead
- libevent
  - non-blocking socket, buffered IO
- openssl
  - SSL, encrypt/decrypt, hash, 以往 C 裡要用這些func其實是非常蛋疼的
- cross-compiling
  - win32, linux, armv7, aarch64...
- 本身沒有 memory leak, 有 GC, 寫法很簡單

# Problem of C

# Go Routine

# Go Channel

# Reference
- https://golang.org/
- https://dave.cheney.net/2014/06/07/five-things-that-make-go-fast
- https://tachingchen.com/tw/blog/From-NodeJs-Scala-to-Go/