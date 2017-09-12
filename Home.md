# Welcome to the Automatic-Generic-Error-Handling wiki!
A nice implementation for good-looking error messages to the user, all in accordance with their corporate identity and User Experience/User Interface design (comparable to [toastr](https://github.com/CodeSeven/toastr)). That component didn’t do very much without having actual error messages to show, but the prospect of having to go through all our code and add handling code all over the place. So I started looking for a super easy, automatic, generic, pragmatic, intelligent solution and found some good things on the same which I would loved to shared with you.

## $exceptionHandler
A seemingly obvious thing to do is to replace the built-in [$exceptionHandler](https://code.angularjs.org/1.2.26/docs/api/ng/service/$exceptionHandler) service to catch any uncaught Error, extract the message and send that to the error messages component. I was happy with that solution for about 2 seconds, until I realised it had two obvious flaws:
1. The error messages it produced were “not really user friendly”
1. A lot of errors never get to the $exceptionHandler!

Flaw 1: Error messages should ideally provide three pieces of information to the user: what went wrong, what was the application trying to do at that time and what can the user do to fix it (if possible)? For example, the message: “An unknown error occurred at the server” doesn’t say much. It would be better to say: “Unable to get the list of documents. An unknown error occurred at the server. Please try again in a few minutes“. With the $exceptionHandler we get a message that says “what went wrong”, but all context is missing (actually, we get a stack-trace, but that is not something an ordinary user is interested in)

Flaw 2: Most of the more interesting operations in data-intensive web applications are asynchronous, including all HTTP calls to the server. In AngularJS asynchronous operations work with promises. With [promises](https://code.angularjs.org/1.2.26/docs/api/ng/service/$q) errors are not thrown and caught. You need to attach callback functions that handle errors.
OK, so that didn’t work out. Let’s take a step back and first implement good error messages manually.

### The hard way
In our case the manual error handling has to be done in the controller, because we don’t want the services to have any knowledge of the error-messages component (especially in case of built-in or third-party services). So what does that look like? Say, we have the following happy-flow code:

