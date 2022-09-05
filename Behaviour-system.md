# Overview

Botcraft has a built-in behaviour tree system. This page will explain the main points of this system. For a more in-depth explanation of behaviour trees, I recommend reading [this article](https://www.gamasutra.com/blogs/ChrisSimpson/20140717/221339/Behavior_trees_for_AI_How_they_work.php) by Chris Simpson.

Basically, it allows to combine simple actions to form complex behaviours, shaped as trees (hence the name). Here is an example to compare the syntax between traditional code and the builder of the botcraft behaviour tree system:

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

The tree can then just be set as the active one of any class deriving from ``TemplatedBehaviourClient`` for the behaviour to be executed on a dedicated thread, without having to worry about concurrent task execution.

If you don't like the behaviour tree system, it's also totally possible to code your behaviour in a more traditional way in a function. Your tree will then just be composed of one leaf calling your function.

A tree only defines a logic flow, when and which function should be executed. It can thus be shared between multiple clients/bots. Trees are applied to a *context* (in our case a client) to actually perform actions following the defined logic.

# Blackboard

To use the behaviour tree system, you have to use a class derived from ``BehaviourClient``, which means that you have a ``Blackboard`` object available. This blackboard can be used to store and retrieve any kind of data, indexed by a string. You can use it to pass data from one leaf to another. This tree will for example send "Hello" then "World!" in the chat, the function ``SayBlackboard`` reading the value stored at the location "Say.msg" in the blackboard.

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

# Tree Leaf

Each leaf of the tree represents an action. Botcraft already has a number of prebuilt actions for basic stuff like pathfinding or digging, but you can also define your own custom ones. They can be any function (including lambdas and std::function) respecting these two conditions:
- the return type must be a Botcraft::Status (enum indicating Success or Failure of the action)
- the first argument must be a reference to an object deriving from ``BehaviourClient`` (that will be the application context of the tree)

These are all examples of valid leaf functions:
```c++
Status Success(BehaviourClient& client) { return Status::Success; }
Status Log(BehaviourClient& client, const std::string& msg) { std::cout << msg << std::endl; return Status::Success; }
auto foo = std::bind(Log, std::placeholders::_1, "foo");
auto bar = [=](SimpleBehaviourClient& client) { return Log(client, "bar"); }
```

A leaf doesn't have to be simple. In fact, a leaf can also call other functions. It's up to you to decide whether you want to have a very generic leaf that you can reuse multiple times in a tree, or a very specific one, that can replace a full part of a tree with a more traditional code style.

# Custom Client

Behaviour trees can be used even with custom client classes, as long as they are derived from ``TemplatedBehaviourClient``. Here is an example of such a client, with an action using the new field and a tree defined with this action. Note that very often, the same thing could be achieved with a ``SimpleBehaviourClient`` and the blackboard.

```c++
class MyClient : public TemplatedBehaviourClient<MyClient>
{
public:
    int foo;
}

Status MyAction(MyClient& client)
{
    std::cout << client.foo << std::endl;
    return Status::Success;
}

auto tree = Builder<MyClient>()
    .leaf(MyAction)
.build()
```

# Yield

Some action like pathfinding or digging, are not performed instantly. In this case, the action can call the ``Yield`` function. This will pause the behaviour thread until the next step. When this next step happens, the action will resume in the same state as before the ``Yield`` call. Tree swapping or stopping can only happen during these pauses, so it's important to add some ``Yield`` call in your action if they are not performed instantly and require some waiting (they will typically replace some ``std::this_thread::sleep_for``).

# Tree components

There are four components that can be used as nodes in a tree: tree, leaf, decorator and composite.

## Tree

A whole tree can be reused as a node in another one by calling ``.tree()`` in the builder. The subtree and the main tree must share the same context type (you can't add a ``BehaviourTree<BehaviourClient>`` as a subtree of a ``BehaviourTree<SimpleBehaviourClient>``).

## Leaf

Leaf are the actions that will be executed by the client. They can be added to a tree using the ``.leaf()`` function. See the leaf section for more details.

## Decorator

A decorator is a special type of nodes that has only one child, and changes its result. Botcraft has some prebuilt decorators such as the succeeder (that always returns Success, independantly of its child result) or the inverter (that converts a Success in a Failure and a Failure in a Success). Custom decorator can also be defined, by inheriting the ``Botcraft::Decorator`` class. To add a decorator in a tree, one can either use the short version for prebuilt ones, or the full type for custom ones. Their declaration has to be closed by a call to ``.end()``.

```c++
auto tree = Builder<SimpleBehaviourClient>
    .sequence()
        .inverter() // <-- shortcut to a predefined decorator
            .leaf(Foo)
        .end()
        .decorator<RepeatUntilSuccess<SimpleBehaviourClient>>(5) // <-- example of a custom decorator with parameter
            .leaf(Foo)
        .end()
    .end()
.build()
```

## Composite

A composite is a special type of nodes that has multiple child, and aggregates their results to get its final result. There are two mains composite, both implemented in botcraft: sequence and selector. A sequence is basically a logical AND between all the children: they are ticked one after the other, returning Failure as soon as one of them fails, or success if they all succeed. A selector is a logical OR: all the children are ticked one after the other, returnin Success as soon as one of them succeeds, or Failure if they all fail. Like for the decorator, custom composite can be defined, by inheriting the ``Botcraft::Composite`` class. To add a composite in a tree, one can either use the short version for prebuilt ones, or the full type for custom ones. Their declaration has to be closed by a call to ``.end()``.

```c++
auto tree = Builder<SimpleBehaviourClient>
    .sequence() // <-- shortcut to a prebuilt composite
        .leaf(Foo)
        .leaf(Foo)
        .leaf(Foo)
    .end()
    .composite<Selector<SimpleBehaviourClient>>() // <-- example of a full composite creation
        .leaf(Foo)
        .leaf(Foo)
        .leaf(Foo)
    .end()
.build()
```