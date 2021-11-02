# Overview

Botcraft has a built-in behaviour tree system. This page will explain the main points of this system. For a more in-depth explanation of behaviour trees, I recommend reading [this article](https://www.gamasutra.com/blogs/ChrisSimpson/20140717/221339/Behavior_trees_for_AI_How_they_work.php) by Chris Simpson.

Basically, it allows to combine simple actions to form complex behaviours, shaped as trees (hence the name). Here is an example to compare the syntax between traditional code and the botcraft behaviour tree system:

<table>
<tr>
<th>Traditional</th>
<th>Behaviour tree</th>
</tr>
<tr>
<td>
<pre>

```c++
bool Behaviour()
{
    if (!FindFood())
        return false;

    if (!Eat())
        return false;

    if (!Say("Hello"))
        return false;

    if (!GoTo(-3, 65, 26))
        return false;

    return true;
}
```

</pre>
</td>
<td>
<pre>

```c++
auto behaviour = Builder<SimpleBehaviourClient>()
    .sequence()
        .leaf(FindFood)
        .leaf(Eat)
        .leaf(Say, "Hello")
        .leaf(GoTo, -3, 65, 26)
    .end()
.build();
```

</pre>
</td>
</tr>
</table>

The tree can then just be set as the active one of any class deriving from ``TemplatedBehaviourClient`` for the behaviour to be executed on a dedicated thread, without having to worry about concurrent execution.

If you don't like the behaviour tree system, it's also totally possible to code your behaviour in a more traditional way in a function. You tree will then just be one leaf calling your function.

A tree only define a logic flow, when and which function should be executed. It can thus be shared between multiple clients/bots. Trees are applied to a *context* (in our case a client) to actually perform actions following the defined logic.

# Blackboard

To use the behaviour tree system, you have to use a class derived from ``BehaviourClient``, which means that you have a ``Blackboard`` object available. This blackboard can be used to store and retrieve any kind of data, indexed by a string. You can use it to pass data from one leave to another. This tree will for example send "Hello" then "World!" in the chat, the function ``SayBlackboard`` reading the value stored at the location "Say.msg" in the blackboard.

```c++
auto behaviour = Builder<SimpleBehaviourClient>()
    .sequence()
        .leaf(SetBlackboardData<std::string>, "Say.msg", "Hello")
        .leaf(SayBlackboard)
        .leaf(SetBlackboardData<std::string>, "Say.msg", "World!")
        .leaf(SayBlackboard)
    .end()
.build();

``` 