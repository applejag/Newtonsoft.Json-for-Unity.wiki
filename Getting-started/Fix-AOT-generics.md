## The problem

Let's say you get this error:

> <code>ExecutionEngineException: Attempting to call method
> 'Newtonsoft.Json.Utilities.CollectionWrapper`1[[System.Int32, mscorlib,
> Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089]]::.ctor'
> for which no ahead of time (AOT) code was generated.</code>

-or, in other (less verbose) words:

> Attempting to call constructor of type 
> `Newtonsoft.Json.Utilities.CollectionWrapper<int>` for which no ahead of time
> (AOT) code was generated.

What's going on here is that you're using a type that the compiler did not see
needed for compiling into the built product.

You most often will come across this error when deserializing some class
containing some field/property of an `IList<>`, `ICollection<>`, `IDictionary<>`
or some other generic, and most usually in AOT targets such as
when building with IL2CPP towards Windows, Android, iOS, or WebGL.

Common collection types that appear with this error:

```cs
System.Collections.Generic.List<T>
System.Collections.Generic.HashSet<T>
System.Collections.Generic.Dictionary<TKey, TValue>
Newtonsoft.Json.Utilities.CollectionWrapper<T>
Newtonsoft.Json.Utilities.DictionaryWrapper<TKey, TValue>
Newtonsoft.Json.Serialization.DefaultContractResolver.EnumerableDictionaryWrapper<TKey, TValue>
```

Similar error might also occur for other types that the below solution still
provides solution for.

## The fix

There is a utility class inside Newtonsoft.Json-for-Unity at
**`Newtonsoft.Json.Utilities.AotHelper`** that allows forcing the compiler to
generate code for a type. To use it you may create a MonoBehaviour script to
enforce some types you know you will be using.

Sample usage:

```cs
using Newtonsoft.Json.Utilities;
using UnityEngine;
 
public class AotTypeEnforcer : MonoBehaviour
{
    public void Awake()
    {
        AotHelper.EnsureList<int>();
    }
}
```

<sup>This script does not need to be added to a GameObject. It just needs to be
compiled. Inheriting from any UnityEngine.Object will ensure to always be
compiled.</sup>

See the [Reference AotHelper][wiki-Reference-Newtonsoft.Json.Utilities.AotHelper] wiki page for more information about the
`AotHelper` and it's methods.

[wiki-Reference-Newtonsoft.Json.Utilities.AotHelper]: https://github.com/jilleJr/Newtonsoft.Json-for-Unity/wiki/Reference-Newtonsoft.Json.Utilities.AotHelper
