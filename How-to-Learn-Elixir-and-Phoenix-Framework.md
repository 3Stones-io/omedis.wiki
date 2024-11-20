To participate as a programmer in this project, you need a basic understanding of Elixir and the Phoenix Framework. While we assume you have some programming experience, you may not have worked with a functional programming language before. This guide will help you get started.

You are not alone but we except you to be able to learn by yourself 80% of the stuff you need. Ask questions but try to solve it by yourself first.

## Install Elixir

To learn Elixir, you need to play with it—so the first step is to install it. Since you may need to work with different Elixir versions over time, the best approach is to use [asdf](https://asdf-vm.com), a version manager that supports both Elixir and Erlang (you need both to run Elixir applications).

Here are the plugins you'll need:

- [asdf-erlang](https://github.com/asdf-vm/asdf-erlang)
- [asdf-elixir](https://github.com/asdf-vm/asdf-elixir)

This project specifies its required versions in the `.tool-versions` file. Make sure your setup matches the versions listed there.

---

## Learn Elixir

Do **not** jump into Phoenix without first learning the basics of Elixir—it will save you time and frustration later. Follow these steps to build a solid foundation:

1. **Beginner's Guide:** Start with the [Elixir Beginner's Guide](https://elixir-phoenix-ash.com/elixir/index.html). This resource introduces the core concepts of the language.

2. **Practice:** Use [Exercism's Elixir Track](https://exercism.org/tracks/elixir/exercises) for hands-on practice. Focus on the "Practice" exercises to solidify your understanding. You don't need to complete all exercises initially—just enough to feel comfortable with the syntax and functional programming concepts. Take your time for this step! Use the help of the free mentors on the platform.

3. **Core Concepts to Focus On:**
   - Immutable data
   - Pattern matching
   - Recursion
   - Processes and message passing (basic concurrency)

4. **Official Documentation:** The [Elixir documentation](https://elixir-lang.org/docs.html) is a good (most times) reference when you need clarification on specific topics.

---

## Learn Phoenix

Once you're comfortable with Elixir, it's time to explore the Phoenix Framework. Phoenix simplifies building web applications by leveraging Elixir's strengths in scalability and concurrency. Here's how to get started:

1. **Getting Started:**
   - [Phoenix Beginner's Guide](https://elixir-phoenix-ash.com/phoenix/index.html) is slightly outdated but still a valuable resource for learning the basics.
   - The [Pragmatic Studio Phoenix Course](https://online.pragmaticstudio.com/courses/phoenix/steps/1) is an excellent and up-to-date guide for beginners.

2. **Key Concepts to Learn:**
   - The MVC (Model-View-Controller) structure of Phoenix
   - Phoenix Contexts and their role in domain modeling
   - Routing and plug architecture
   - Ecto (Phoenix's database wrapper) for querying and managing data

---

### LiveView

LiveView is a core technology in this project, enabling real-time updates to the webpage without requiring JavaScript. To understand and use LiveView effectively:

- Take the [Pragmatic Studio LiveView Course](https://online.pragmaticstudio.com/courses/liveview-2ed-pro/steps/1). It provides a thorough introduction to LiveView concepts and usage.

Key LiveView concepts to focus on:
- Stateful vs. stateless components
- Handling events (e.g., `phx-click`, `phx-submit`)
- Managing assigns and minimizing latency

---

## Recommended Tools

A good editor can greatly enhance your productivity and happiness as a developer. Here are some options:

- [Zed](https://zed.dev): A fast editor with excellent pair programming functionality and good AI-powered features.
- [Cursor](https://www.cursor.com): Another editor with strong AI support, making it easier to work efficiently.
- [Visual Studio Code](https://code.visualstudio.com): A popular choice among developers, serving as the foundation for Cursor.

### Extensions for Pair Programming

If you're using Visual Studio Code or Cursor, consider installing [Live Share](https://visualstudio.microsoft.com/services/live-share/) for collaborative pair programming.

---

## Misc

### The Elixirforum

The Elixir community uses https://elixirforum.com to help each other. Create an account and ask questions. Don't be shy!

### ChatGPT

https://chatgpt.com and other LLMs are a great tool to learn Elixir and to improve. But be aware that Elixir and Phoenix is still fast moving development wise. Many LLMs use too old data to help you with current version. But it is always worth a try and LLMs are a great help for refactoring existing code.
