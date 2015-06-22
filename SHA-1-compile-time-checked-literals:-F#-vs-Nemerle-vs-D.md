## F Sharp

The only way to check that a string is a valid hexadecimal one and it's length is exactly 40 characters, is using type providers. Actually, I've written [one](https://github.com/vasily-kirichenko/FSharp.Data.HexProvider). It looks like this:
```fsharp
[<TypeProvider>]
type Sha1Provider (_config: TypeProviderConfig) as self =
    inherit TypeProviderForNamespaces()

    let ns = "FSharp.Data"
    let asm = Assembly.GetExecutingAssembly()
    let hexType = ProvidedTypeDefinition(asm, ns, "Sha1", Some typeof<obj>, HideObjectMethods = true)
    let parameters = [ProvidedStaticParameter("HexString", typeof<string>)]
    let cache = new MemoryCache("Sha1Provider")

    do hexType.DefineStaticParameters(parameters, fun typeName args ->
        let value = 
            lazy
                let root = ProvidedTypeDefinition(asm, ns, typeName, Some typeof<obj>, HideObjectMethods = true)
                let hexString = args.[0] :?> string
                let arr = HexParser.parseString (Some 20) hexString
                let valueProp = ProvidedProperty("Value", typeof<byte[]>, IsStatic = true, 
                                                 GetterCode = (fun _ -> <@@ arr @@>))
                root.AddMember(valueProp)
                root
        cache.GetOrAdd (typeName, value))

    do self.AddNamespace(ns, [hexType])
       self.Disposing.Add <| fun _ -> cache.Dispose()
```
It includes caching and `HexParser` module is not shown here, but those details are not important here. It's simple and it parse the hex string in compile time, which is a plus.

Usage:
```fsharp
let sha1 = Sha1<"08494b448aa5b1de963731c21344f80301020304">.Value // byte[]
```
For invalid strings it perfectly reports the exact error (both in VS and by the compiler).

## Nemerle

Nemerle has full fledged macros, which strictly more powerful than F#'s Type Providers. Let's see if they allow solving the task in an elegant way.

```nemerle
public macro sha1(str) {
   HexImpl.Transform(Macros.ImplicitCTX(), 40, str)
}
module HexImpl {
   public Transform(typer: Typer, length: byte, str: PExpr) : PExpr {
       Macros.DefineCTX(typer);
       match (str) {
        | <[ $(s: string) ]> => 
           def allowedChars = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9', 'A', 'B', 'C', 'D', 'E', 'F'];
           if (s.Length :> byte != length) {
               Message.Error($"Expecting string of size $length.");
               <[]>
           }
           else if (!s.ForAll(allowedChars.Contains)) {
               Message.Error("Expecting hex string.");
               <[]>
           }
           else {
               <[
                   def stringToByteArray(hex: string) {
                       $[0..hex.Length - 1]
                        .Where(x => x % 2 == 0)
                        .Select(x => Convert.ToByte(hex.Substring(x, 2), 16))
                        .ToArray()
                   }
                   
                   stringToByteArray($s);
               ]>
           }
        | expr => throw Exception($"Expected hex string, but got $expr.");
       }
   }
}
```
I have not managed to write this macros in such a way that `stringToByteArray` was executed in compile time, so it's injected to the target code. If anyone can point me how to fix it, I'll be very glad. 

Usage:
```nemerle
def x = sha1("0102030405060708091011121314151617181920"); // array[byte]
```
VS integration shows error "unbound name `sha1'" for all strings - valid and invalid, which is a huge bug. The compiler shows correct errors though. 

## D

```d
template sha1(string hexStr) {
	static if (hexStr.length != 40)
		static assert (0, "Hex string should be of length 40, but it's length is " 
                                  ~ to!string(hexStr.length) ~ ".");
	enum sha1 = 
		hexStr
		.chunks(2)
		.map!(twoDigits => twoDigits.parse!ubyte(16))
		.array();
}
```
Usage:
```d
auto x = sha1!"0102030405060708090A0B0C0D0E0F1012131415"; // immutable(ubyte)[]
```
Yes, that's it. Beautiful. Note that the template is defined in the same file as its usage. Contrast this with F# and Nemerle where you have to place your Type Provider / macros into a dedicated assembly.

## Compilation performance

The ability to do metaprogramming in a language can be nullified if the feature is not implemented efficiently. If your macros/type provider/template is used hundreds of times in a code base, it should not slow down compilation time significantly. 

So let's create a source file where our SHA1-meta thing is used 100 times and see whether it increase compilation time.

// TODO write the actual code