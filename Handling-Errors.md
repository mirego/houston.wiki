# Handling Errors

## Errors vs. Cancellation

When you `yield` a promise or async function call, your task function will pause execution until one of three things happens:

1. The promise fulfills/async function returns, and your task will continue executing from that point.
2. The promise rejects/async function throws, and your task will automatically `throw` an error from that point.
3. Something causes the task to be canceled, which has the behaviour described below.

The [Task Function Syntax docs](https://github.com/mirego/houston/wiki/Defining-Tasks) demonstrates how you can use standard JavaScript `try/catch` blocks to catch exceptions thrown when you yield a rejecting promise, but what about cancelation? Are cancelations considered exceptions/errors, or something else?

In Houston, cancellation is considered a third kind of "completion" (the other two being a successful return from a function, and throwing an exception from a function). Specifically, this means that if a task is canceled while it is paused on a yield, the task will essentially return from that point, it will skip any `catch(e) {}` blocks it is in, but it will execute any `finally {}` blocks. The benefit of this behaviour is that:

1. `finally` blocks will always run and can be used for cleanup logic*
2. You don't have to distinguish between cancellation and thrown exceptions in your `catch` blocks (which you'd annoyingly have to do if cancelation were considered just another type of error).

_* While finally blocks are nice for cleanup logic, make sure you're leveraging the power of [Task Modifiers](https://github.com/mirego/houston/wiki/Task-Modifiers) and `.isRunning` / `.isIdle` task properties as much as possible so that you're not manually re-implementing a lot of the implicit state that Houston provides you for free, e.g. you should avoid manually toggling the visibility of a loading spinner within a task if you could accomplish the same thing using the `.isRunning` property on a task._

### Example

Both of the buttons below will (re)start `myTask` when clicked. If you click the buttons quickly, it will cause the currently running task to cancel from the `yield` where it is paused. Notice how cancelations don't increment the `errorsCount` property because cancelations skip the `catch` block.

```jsx
import { useState } from 'react';
import { useTask, timeout } from '@mirego/houston';

export default function TestComponent() {
  const [completionsCount, setCompletionsCount] = useState(0);
  const [errorsCount, setErrorsCount] = useState(0);
  const [finallysCount, setFinallysCount] = useState(0);

  const myTask = useTask({restartable: true}, function* (doError) {
    try {
      yield timeout(1000);

      if (doError) {
        throw new Error('Boom');
      }
    } catch (error) {
      setErrorsCount((errorsCount) => errorsCount + 1);
    } finally {
      setFinallysCount((finallysCount) => finallysCount + 1);
    }

    setCompletionsCount((completionsCount) => completionsCount + 1);
  });

  return (
    <div>
      <button onClick={() => myTask.perform(false)} type="button">
        Run to Completion
      </button>

      <button onClick={() => myTask.perform(true)} type="button">
        Throw an Error
      </button>

      <ul>
        <li>Task State: {myTask.state}</li>
        <li>Completions: {completionsCount}</li>
        <li>Errors: {errorsCount}</li>
        <li>Finally block runs: {finallysCount}</li>
      </ul>
    </div>
  );
}
```
