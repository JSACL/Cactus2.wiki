# Dynamic Dispatcher
A dynamic dispatcher is a system to dynamically dispatch method-call using type.
The most useful implementation is `IndexedDynamicDispatcher`.

# Indexed Dynamic Dispatcher
Key|Descrption
-|-
Name|`IndexedDynamicDispatcher`
File|`Assets/Nonno.Assets/IndexedDynamicDispatcher.cs`
Namespace|`Nonno.Assets`
Thread|Unsafe

## Method
Signature|Description
-|-
`Overload<T>(Action<T>)`|配送先のメソッドを目します。追加した列びで配送先のメソッドが決定されます。
`Unload<T>()`|配送先のメソッドを除きます。
`Dispatch(object)`|オブジェクトを配送します。