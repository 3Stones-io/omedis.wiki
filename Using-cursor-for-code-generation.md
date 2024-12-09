### **1. Understand the Use Case**
Before starting, ask:
- **What problem should the code solve?**
- **Should the solution adhere to functional programming principles?**
- **Are there specific Elixir features to use (e.g., pattern matching, GenServers)?**

#### Example Use Case:
- **Problem**: Generate an Elixir function to filter even numbers from a list.
- **Feature to use**: Use the `Enum` module.
- **Detail Level**: Provide beginner-friendly explanations and inline comments.

---

### **2. Crafting an Effective Prompt**

A good prompt for Elixir should:
1. **Clearly Define the Task**: What the function/module should do.
2. **Specify Features or Constraints**: Use of specific modules (`Enum`, `GenServer`), adherence to functional programming.
3. **Request Additional Details**: Comments, tests, or explanations.

#### Example Prompt:
```
Write an Elixir function named `filter_even_numbers/1` that takes a list of integers and returns a list containing only the even numbers. 
- Use the `Enum` module to implement the solution. 
- Include inline comments explaining each step of the code.
- Write a doctest to show an example of how the function works.
```

---

### **3. Example Outputs from the Prompt**

#### Code:
```elixir
defmodule NumberFilter do
  @moduledoc """
  A module for filtering numbers from a list.
  """

  @doc """
  Filters even numbers from a list of integers.

  ## Examples

      iex> NumberFilter.filter_even_numbers([1, 2, 3, 4, 5, 6])
      [2, 4, 6]

      iex> NumberFilter.filter_even_numbers([7, 9, 11])
      []

  """
  def filter_even_numbers(numbers) do
    # Use Enum.filter to keep only the even numbers
    Enum.filter(numbers, fn number ->
      # Check if the number is even
      rem(number, 2) == 0
    end)
  end
end
```

---

### **4. Iterative Refinement**
If the initial output doesn't meet your needs:
- Adjust the prompt to add clarity or specific constraints.
- Provide examples of desired input and output formats.

#### Refined Prompt Example:
```
Write an Elixir function named `filter_even_numbers/1` that:
1. Accepts a list of integers and returns only the even numbers.
2. Implements the solution using `Enum.filter`.
3. Adds a guard clause to validate the input is a list of integers.
4. Includes doctests for at least two test cases.
5. Provides an example of how to call the function in an `iex` session.
```

---

### **5. Experiment with Advanced Concepts**
For more complex use cases:
- **Concurrency**: Request a GenServer implementation.
- **Pipelines**: Ask for pipeline operators (`|>`) for chaining.
- **Testing**: Generate `ExUnit` test cases.

#### Example Prompt:
```
Write a GenServer module in Elixir that:
1. Maintains a counter as its state.
2. Provides functions to increment, decrement, and get the current value of the counter.
3. Includes an example of how to start the GenServer and call its functions.
4. Includes `ExUnit` tests for all the GenServer functions.
```

---

### **6. Best Practices**
- **Be Explicit**: Elixir has powerful abstractions; make sure to specify their use.
- **Iterate**: Review the AI's output and refine your prompt as needed.
- **Request Comments**: This helps understand complex Elixir concepts.
- **Include Tests**: Good prompts encourage testable code, which aligns with Elixir's robust testing culture.

---

By following these principles, you can effectively leverage AI to generate high-quality Elixir code.