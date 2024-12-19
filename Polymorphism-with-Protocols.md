_Problem: we would like to display a user identification string for example a name or an email on a web page by converting the User struct to a string._

_Solution:_
Polymorphism is a programming concept where the same operation or function can behave differently depending on the type of input or object it is acting upon. It allows for runtime decisions about which specific implementation of a method or function to execute, based on the data's type or class. This promotes flexibility and reusability in code by enabling diverse behaviors for different objects while adhering to a common interface.

In Elixir, polymorphism is achieved using protocols, which provide a mechanism for polymorphic dispatch. Protocols define a set of functions that can be implemented differently for various data types. For example, popular protocols in Elixir include `Enumerable` and `Collectable`.

## Protocol Basics
A protocol is a module where functions are declared but not implemented. The implementation logic depends on the type of the first argument, which determines which implementation of the protocol is invoked. Here's an example of defining a protocol:

```elixir
defprotocol Phoenix.HTML.Safe do
  def to_iodata(data)
end
```
In this example:

- The protocol Phoenix.HTML.Safe declares a single function to_iodata/1 without implementing it.
- At runtime, the type of the first argument (data) determines the specific implementation to be executed.

### Example Usage:
If Phoenix.HTML.Safe is implemented for atoms, you can call:

```elixir
Phoenix.HTML.Safe.to_iodata(:atom)
```
However, if you try to use the protocol on an unsupported type:

```elixir
Phoenix.HTML.Safe.to_iodata(MyModule)
```
It raises an error because the protocol is not implemented for the given type.

## Implementing a Protocol
To implement a protocol for a specific type, Elixir provides the `defimpl` macro. For example, implementing `Phoenix.HTML.Safe` for datetime would look like this:

```elixir
defimpl Phoenix.HTML.Safe, for: NaiveDateTime do
  defdelegate to_iodata(data), to: NaiveDateTime, as: :to_iso8601
end
```
- The `for:` option specifies the type for which the protocol is implemented. Valid types include `Tuple`, `Atom`, `List`, `Map`, `BitString`, `Integer`, `Float`, `Function`, `PID`, `Port`, or `Reference`, and custom modules like `MyApp.User`.
- You can also use the `Any` type to provide a fallback implementation for cases where a specific type isn’t covered.

### Example: Custom Module Implementation
```elixir
defimpl Phoenix.HTML.Safe, for: MyApp.User do
  def to_iodata(user) do
    user.full_name || Ash.CiString.value(user.email)
  end
end
```
Now, calling `Phoenix.HTML.Safe.to_iodata(%MyApp.User{name: "Heidi"})` would return a safe string to use in our HTML template.

Now, you were displaying the user's name in a HEEX template, you would have it like this:
```elixir
def render(assigns) do
  ~H"""
   <h1> @current_user </h1>
  """
end
```
