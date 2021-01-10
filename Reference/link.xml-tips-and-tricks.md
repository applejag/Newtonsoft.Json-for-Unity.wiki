<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
## Table of contents

- [Embed `link.xml` in UPM package](#embed-linkxml-in-upm-package)
- [Wildcards](#wildcards)
- [Nested types](#nested-types)
- [Property backing fields](#property-backing-fields)
- [Anonymous types](#anonymous-types)
- [Lambda/anonymous functions](#lambdaanonymous-functions)
- [Class operator methods](#class-operator-methods)
- [Class constructors](#class-constructors)
- [Class finalizers](#class-finalizers)
- [Out/in/ref parameters](#outinref-parameters)

<!-- markdown-toc end -->

# Embed `link.xml` in UPM package

<sup>[&uarr; Back to table of contents.](#table-of-contents)</sup>

As mentioned in [Where to place the `link.xml`](https://github.com/jilleJr/Newtonsoft.Json-for-Unity/wiki/Reference-link.xml#where-to-place-the-linkxml)
Unity does not look for `link.xml` files in referenced UPM packages.

You have two main options:

1. Add a section to your `README.md` telling your users to create a `link.xml`
   file themselves in their `Assets/` directory and add given content you
   specify.

2. Embed your `link.xml` inside a precompiled assembly inside your package.

We will be going through option 2:

1. Create a .NET project, if you don't have one already.
   (Can be C#, F#, VB, _whatever_, as long as it has a `.*proj` file)

2. Add your `link.xml` file to your project. Recommended to place it at
   `Resources/link.xml`.

3. Add the following to your `.*proj` file (ex: `.csproj`):

   ```xml
     <ItemGroup>
       <EmbeddedResource Include="Resources\link.xml">
         <LogicalName>MyAssemblyName.xml</LogicalName>
       </EmbeddedResource>
     </ItemGroup>
   ```
   
   The file must be an embedded resource, and if you omit the `<LogicalName>`
   property then the resource will get a generated name with the assembly name
   prefixed on the files name. Even if you name your file `MyAssemblyName.xml`,
   without `<LogicalName>` that embedded resource will then have the name
   `MyAssemblyName.MyAssemblyName.xml`, which Unity will then not find.
   
4. Replace `MyAssemblyName` with the name of your assembly.

5. Compile and include the DLL in your package. For most cases, you can
   precompile all your C# code you would anyway include into your package
   to get much faster compiling and loading for the user, at the cost of a
   little bigger package size.
   
The above solution is used in Newtonsoft.Json-for-Unity, as can be seen
here: <https://github.com/jilleJr/Newtonsoft.Json-for-Unity/blob/bfd8ab8/Src/Newtonsoft.Json/Resources/link.xml>

# Wildcards

<sup>[&uarr; Back to table of contents.](#table-of-contents)</sup>

UnityLinker supports wildcards (`*`) on the `fullname` attribute.

The wildcard character, *, means "match any number of any characters
(including 0 length)"

Example usages:

```xml
<linker>
    <!-- will match any assembly starting with "Newtonsoft."
      for exampleL
        Newtonsoft.Json
        Newtonsoft.Json.Tests
        Newtonsoft.Bson
        Newtonsoft.Dson
    -->
    <assembly fullname="Newtonsoft.*" />

    <assembly fullname="Newtonsoft.Json">
        <!-- will match any type inside Newtonsoft.Json.Serialization
          ending with "NamingStrategy" 
          for example:
            Newtonsoft.Json.Serialization.SnakeCaseNamingStrategy,
            Newtonsoft.Json.Serialization.CamelCaseNamingStrategy
            Newtonsoft.Json.Serialization.KebabCaseNamingStrategy
        -->
        <type fullname="Newtonsoft.Json.Serialization.*NamingStrategy" />

    </assembly>

    <assembly fullname="MyAssembly">
        <!-- will match all anonymous types inside the assembly MyAssembly -->
        <type fullname="&lt;&gt;f_AnonymousType*" />
    </assembly>
</linker>
```

# Nested types

<sup>[&uarr; Back to table of contents.](#table-of-contents)</sup>

//todo

# Property backing fields

<sup>[&uarr; Back to table of contents.](#table-of-contents)</sup>

Specifying a `<property>` element should be enough to target a backing field,
but if for some reason that is not enough you can in addition target the backing
field separately.

```cs
namespace MyAssembly {
    public class MyClass {
        public int MyProperty1 { get; set; }
        public int MyProperty2 { get; set; }
    }
}
```

```xml
<linker>
    <assembly fullname="MyAssembly">
        <type fullname="MyAssembly.MyClass">
            <!-- the name of a backing field is "<PropertyName>k_BackingField" -->
            <field name="&lt;MyProperty1&gt;k_BackingField" />
            <field signature="System.Int32 &lt;MyProperty2&gt;k_BackingField" />
        </type>
    </assembly>
</linker>
```

# Anonymous types

<sup>[&uarr; Back to table of contents.](#table-of-contents)</sup>

//todo

# Lambda/anonymous functions

<sup>[&uarr; Back to table of contents.](#table-of-contents)</sup>

//todo

# Class operator methods

<sup>[&uarr; Back to table of contents.](#table-of-contents)</sup>

//todo

# Class constructors

<sup>[&uarr; Back to table of contents.](#table-of-contents)</sup>

//todo

# Class finalizers

<sup>[&uarr; Back to table of contents.](#table-of-contents)</sup>

//todo

# Out/in/ref parameters

<sup>[&uarr; Back to table of contents.](#table-of-contents)</sup>

//todo
