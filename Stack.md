A stack is exactly what it sounds like, you're "stacking" data on top of itself.<br>
<br>
A stack data structure usually has two methods: Push and Pop. <br>
Push adds a new piece of data to the top of the stack, and Pop removes the item at the top of the stack.<br>
Think of it like stacking china plates, you can't remove one from the middle without taking everything over it off of the stack first.<br>
<br>
Stacks are really useful for when you want to store data to come back to later. For instance, local program memory is stored in a stack, so when you call new functions their scopes are pushed to the stack, and when you return that function's memory is popped from the stack. Another great example is parsing. When you're parsing something, often you'll have something inside of another thing. You can save the containing statement for later and only work on the inside statement, and do this indefinitely but always come back to things in order when you pop back.<br>
<br>
Stacks can work in two ways. They can either be a disguised linked list where a node is added every time data is pushed, and one removed for every pop. Or there could be memory continuously allocated in an array, where there is an iterator variable that stores the current index of the top element.