Debouncing and throttling are two techniques used in JavaScript to optimize the performance of event handlers, especially for events that may be fired rapidly or frequently, such as scrolling, resizing, or typing. Both techniques help reduce the number of times a function is called, thereby improving the efficiency of your code and avoiding performance issues.

### Debouncing:
Debouncing is a technique that limits the rate at which a function is executed. It ensures that the function is only called after a certain delay has passed since the last invocation of the event.
The idea is to wait for a pause in the event before executing the function. If the event occurs again within the debounce delay, the timer is reset.
Debouncing is useful for scenarios where you want to delay the execution of a function until the user has stopped interacting with an input field or scrolling a page.
Example using a debounce function:

   > function debounce(func, delay) {
>      let timeout;
>      return function() {
>        const context = this;
>        const args = arguments;
>        clearTimeout(timeout);
>        timeout = setTimeout(() => {
>          func.apply(context, args);
>        }, delay);
>      };
>    }

>    const debouncedFunction = debounce(() => {
>      console.log('Function executed after debounce delay');
>    }, 300);

>    window.addEventListener('scroll', debouncedFunction);

### Throttling:
Throttling is a technique that limits the rate at which a function is called by ensuring that it is not executed more than once within a specified interval.
Unlike debouncing, throttling guarantees that the function is called at regular intervals, but not more frequently than the specified interval.
Throttling is useful for scenarios where you want to limit the frequency of a function's execution, such as handling scroll or resize events.
Example using a throttle function:

>    function throttle(func, interval) {
>      let lastTime = 0;
>      return function() {
>        const currentTime = Date.now();
>        if (currentTime - lastTime >= interval) {
>          func.apply(this, arguments);
>          lastTime = currentTime;
>        }
>      };
>    }

>    const throttledFunction = throttle(() => {
>      console.log('Function executed at regular intervals');
>    }, 300);

> window.addEventListener('scroll', throttledFunction);

Both debouncing and throttling are valuable techniques for optimizing the performance of event handlers and ensuring a smoother user experience in web applications. The choice between them depends on the specific requirements of your application and the behavior you want to achieve for your event handlers.