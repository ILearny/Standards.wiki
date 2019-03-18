### Task
- Creating a Task in parallel (depends on # of cores also)
  - Single core: threads are shared - Still best for responsiveness (ex: main thread is for UI)
  - Multi Core: threads run in parallel
```
using System.Threading.Tasks;

Task t = new Task( _code_ );
t.Start();
```