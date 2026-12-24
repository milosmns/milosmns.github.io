---
layout: post
title: This AI Agent Writes Its Own Story
description: A software development experience building an autonomous AI agent Abot, using AI coding and brainstorming assistants - the benefits, challenges, and insights gained

date: 2024-09-28 15:00:00 +0100
image: '/images/posts/robot-mirror.jpg'
tags: [op-ed, blog, writing, tech, software, ai]
featured: true
---

## The Spark

Whether 2024 turns out to be a genuine platform shift or just another hype cycle, the daily friction is real. I've been juggling a dozen AI tools, each with its own quirky API or interface – logging in and out, testing alternatives, and bouncing between apps on my phone and laptop.

The goal was straightforward: wire external and internal tools into a single, language-driven interface. Large Language Models (LLMs) fit naturally here because they can interpret messy human intent and translate it into structured tool calls. ChatGPT is the most recognizable name in the space, and it's one of several models I use alongside others.

To learn more about the internals of LLMs, check out these resources:

  - 📜 [Attention Is All You Need](https://arxiv.org/pdf/1706.03762) from Google Research
  - 📜 [Improvements from Generative Pre-Training](https://www.cs.ubc.ca/~amuham01/LING530/papers/radford2018improving.pdf) from OpenAI Research

That friction is what led me to build **<font color="#FAA">Abot</font>** – a unified chat control center wired directly into the messaging apps I already live in. No more app-hopping, no more account juggling: one interface routing to whichever tools and models fit the job.

_Note: At the time of writing, it only supports Telegram and WhatsApp, and the feature set is still early – with more integrations planned._

Once I got into development, I started brainstorming with the very assistant I was building – kicking around roadmap ideas and features users might actually want. It felt like pairing with a tireless coworker who never sleeps (or asks for equity).

**<font color="#FAA">Abot's</font>** codebase evolved quickly alongside its co-authors ([Gemini](https://gemini.google.com), [ChatGPT](https://chatgpt.com), [GitHub Copilot](https://github.com/features/copilot), and [Claude](https://claude.ai)). It started as a closed-source prototype in Firebase Functions with TypeScript, moved to a Dockerized Node.js service on a VPS, then to Flask in Python, and eventually settled into what it is as of this writing: an open-source FastAPI service written entirely in Python that scales cleanly on Kubernetes.

At this point, it's no longer just a personal utility. It serves **41** people (friends and family) and handles over **450** requests a day – not bad for a weekend scratch-your-own-itch project. I don't know if I will spend time to grow it further or not, but I do know that I have more itches to scratch.

Curious to peek under the hood? Check it out:

  - [Abot's showcase page](https://abot.appifyhub.com)
  - [Abot's source code](https://github.com/appifyhub/abot-backend)
  - Meet Abot [on Telegram](https://t.me/the_agent_abot) or [on WhatsApp](https://wa.me/16185982158) (in limited beta)

One early lesson: don't build a clever prison. The mobile era taught us how sticky defaults get – the same gravity is forming in AI. OpenAI, Anthropic, Google, xAI: great companies, great tools, but none deserves a monopoly over your workflow and daily life. From day one, <font color="#FAA">Abot</font> was designed to keep the doors open. Providers are swappable; prompts, history, and artifacts stay portable; and a self-hosted path is always in reach.

Below are the architectural choices, prompting habits, and real-world friction points from building it.

{:refdef: style="text-align: center;"}
![Engineering](/images/posts/ai-brain.png)
{: refdef}

---

## Building with LLMs

I decided to use LLMs to help write this assistant. Having an infinitely patient coding partner that has seen a huge share of public code can change how quickly you move – especially once you stop treating it like smarter autocomplete and start using it across design, generation, and review.

Like any powerful tool, the results depend heavily on how you direct it. Prompting an LLM now feels a lot like handing a complex spec to a fast, well-read, overly literal junior engineer. While building Abot, Claude became my go-to for file analysis and code generation.

### 🔗 &nbsp; Walled gardens in AI

Let's start with a basic premise: **single-provider dependence is risky**.

  1. Access can vanish overnight – trip an opaque Terms of Service rule or land on the wrong side of a policy change, and you're locked out. We've seen this play out repeatedly with Instagram, Twitter, Reddit, and plenty of other platforms.
  1. Prices can climb at will. Your data, history, and habits are sunk costs – will you really migrate when a subscription creeps up $1 this month and another $1 next month? Probably not. Most of us have lived through that exact pattern with mobile ecosystems and cloud storage.
  1. As of 2024, none of the mainstream AI labs are profitable. I don't expect that to change any time soon. When the bill comes due, the incentives tilt toward monetizing your attention and workflow – nudging you into one walled-off assistant, inserting ads, or quietly degrading quality.
  1. If your AI tools are closed and proprietary, leaving is impractical even when you want to. You can't cleanly export your prompts, settings, history, or artifacts, so you stay locked into whatever format the vendor controls... think about Android vs iOS.

This is why AI systems need portability and openness by default: ideally open-source, self-hostable, and modular. Make everything exportable. Avoid hard-wiring to a single SDK. Put adapter layers in front of models and providers so you can swap them out, and keep a self-hosted path working even if you rely on hosted APIs day to day.

With those guardrails in place, here is the four-step workflow I used to build this agent with LLM assistance.

### 👁️ &nbsp; Context

To save time, I usually try to have as little conversation with the model as possible. I start off by setting the stage and providing the **context** – I explain why we have the task ahead of us.

{:refdef: style="text-align: center;"}
![Claude Prompt](/images/posts/claude-prompt-example.png)
*Context-setting for Claude*
{: refdef}

Setting context well comes down to precision: say what matters and leave out noise. Occasionally you can use a [zero-shot prompt](https://www.youtube.com/watch?v=ZTaHqdkxUMs) for a task the model hasn't explicitly seen before – though since LLMs have already seen plenty of coding tasks, standard engineering context was usually enough.

### 🎯 &nbsp; Goal

Next, I usually define the mission that the model can understand well, and I share the **first tasks** with it – I explain what I expect the outcome to be. If your LLM is facing a complex task, you should include an additional [chain-of-thought prompt](https://www.promptingguide.ai/techniques/cot), or maybe a [directional stimulus prompt](https://www.promptingguide.ai/techniques/dsp) if working with large file inputs.

{:refdef: style="text-align: center;"}
![Claude Task](/images/posts/claude-files-example.png)
*Task assignment for Claude*
{: refdef}

While I can read and write code in many languages, including Python, writing `.py` was never my full-time job. With LLMs, I can speed up my Python output significantly and contribute as if I did it before. Unfortunately (or fortunately), LLMs are still unable to write high-quality code on the first attempt – so in most cases I wanted to edit or simplify the generated code, and test everything manually before I ask it to write tests.

##### Working with AI in my code editor

For some code blocks, I felt like it is faster to do the coding myself (or with the help of an in-place coding assistant). I also see a lot of people praising [Cursor](https://cursor.com) (the AI code editor) – I played with it for a short time but didn't like it. I don't mind using GitHub Copilot though, but I've also started developing a habit of waiting needlessly for it to complete my lines. My advice is to beware of this issue and ensure you're balancing your work with AI completion.

In-place coding assistance was most useful to me with clear instructions included, e.g. when there's a function name and a comment explaining what I plan to do:

```python
def digest_md5(content: str) -> str:
  # TODO: implement a string-to-string hashing using MD5
  # Note: I know it's unsafe, it doesn't matter here
```

Then, the assistant knows what to implement and has a higher success rate.

```python
def digest_md5(content: str) -> str:
  hash_object = hashlib.md5()
  hash_object.update(content.encode("utf-8"))
  return hash_object.hexdigest()
```

### 🔡 &nbsp; Additional Input

Once the context is set and the task is clear, I provide any additional information and **input** on which the LLM will operate – I give it all of the information _that I would use_ to complete the same request. In the previous example, I've given it some existing files from my project. In the following example, I'm giving it additional tests to get inspired by.

{:refdef: style="text-align: center;"}
![Claude Input](/images/posts/claude-tests-example.png)
*Additional input for Claude*
{: refdef}

Claude supports projects where you can upload a collection of files as a shared knowledge base. At the time of writing, if you need a genuinely massive context window, Gemini Pro is still the only practical option.

### 🔄 &nbsp; Iteration

When I have the results, I check them. Sometimes I need to course-correct and **iterate** – all LLMs mess up frequently, and then I simply go back and put more constraints into the original prompts. Once that's done, I try the same process again (and again, and again) … until I've found a good sequence of prompts.

For writing tests, I simply paste the test results to the LLM and it's able to figure out what's wrong. I would **iterate** like that until all the tests pass.

{:refdef: style="text-align: center;"}
![Claude Iteration](/images/posts/claude-iteration-example.png)
*Course-correction for Claude*
{: refdef}

Getting the production code right first, backed by manual verification, gives me much higher confidence in the LLM-generated tests that follow. This four-step loop produced more than 80% of Abot's codebase.

It wasn't smooth sailing, though. Here is where the models consistently tripped up.

{:refdef: style="text-align: center;"}
![Iteration](/images/posts/robot-process.png)
{: refdef}

---

## 2024 AI, Meet Reality

If you've built anything non-trivial with AI coding assistants, you know the output is rarely turnkey. Even when a model nails the happy path, it can make baffling mistakes the moment real-world constraints show up.

### 🐌 &nbsp; Functional vs. Non-Functional requirements

LLMs are already solid at functional requirements. Need a function to compute an MD5 hash? Easy. Expecting efficient, scalable, maintainable code out of the box is a different story – plan on doing real editing.

Here's an example where it over-complicates (although it's functionally correct).

```python
def get_extension_of(file_path: str) -> str | None:
  parsed_uri = urlparse(file_path) # imported from urllib.parse
  path_segments = parsed_uri.path.strip("/").split("/")
  if path_segments:
    last_segment = path_segments[-1] # file name + extension
    if "." in last_segment:
      extension_raw = last_segment.split(".")[-1]
      extension = extension_raw.lower()
      return extension
  return None
```

However, considering the control I have over what `file_path` can contain, I prefer a simpler approach:

```python
file_path.split(".")[-1].lower() if "." in file_path else None
```

There were many similar examples where it didn't have enough context, or simply overcomplicated the implementation. From what I understand of its behavior, it doesn't "think deeply" about the problem – which is not something I expect, but I do see it.

Here, the model doesn't notice that the extension (if any) is simply the suffix of `file_path`, so it decomposes the entire URI from scratch. You can steer around this by asking it to **break down** the problem first, giving it **full context**, and then asking it to **simplify** the implementation. None of the LLMs I've tried do that on their own – and they rarely pause to ask clarifying questions.

### 🔒 &nbsp; Encapsulation issues

Generally speaking, testing `_internal` or `__private` methods can violate encapsulation by exposing implementation details that should remain hidden. It can lead to fragile tests, where changes in the internal implementation cause frequent test failures, making maintenance difficult. This practice may also indicate that the class is not well-structured, suggesting a need for refactoring. Instead, testing only the public methods ensures that you validate the class's behavior rather than its implementation.

LLMs will happily write tests that reach straight into private methods, ignoring basic encapsulation boundaries. Here's an example:

```python
# main: UserSupportManager
def __validate_invoker(self):
  user_id = UUID(hex = self.invoker_user_id_hex)
  db_user = self.user_dao.get(user_id)
  if not db_user:
    raise ValueError(f"User '{user_id}' 404")
  self.invoker = User.model_validate(db_user)

# test: UserSupportManagerTest
def test_validate_invoker_success(self):
  self.mock_user_dao.get.return_value = self.user
  self.manager._UserSupportManager__validate_invoker() # whoops
  self.assertEqual(self.manager.invoker, self.user)
```

I actually left a few of these in – partly as an experiment to see how the test suite held up over time, and partly because they did catch real bugs. In practice, the non-Gemini models couldn't hold enough surrounding context to exercise these paths through the public interface alone, and Gemini's code generation quality wasn't usable for this codebase at the time.

### 🧱 &nbsp; Package locations

Package navigation was another recurring headache – wrong imports, broken mock paths, and non-existent test methods. Here's an example:

```python

@patch("user_support.UserSupportManager.load") # doesn't exist
@patch("prompts.support_request_generator") # doesn't exist either
def test_generate_issue_description(self, mock_generator, mock_load):
  mock_load.return_value = "template"
  mock_generator.return_value = "prompt"
  llm_fn = "_UserSupportManager__llm"
  with patch.object(self.manager, llm_fn) as mock_llm:
    mock_llm.invoke.return_value = AIMessage("description")
    # again a private call, whoops
    description = self.manager._UserSupportManager__generate_issue_description()
  self.assertEqual(description, "Generated description")
```

Naturally, this test fails with something like "mock target not found". It takes several attempts for it to identify the correct package structure.

To be fair, Python doesn't declare package locations at the top like many other languages do, so the only way to work around this issue is to either add a comment at the top of each file specifying its package (bad for refactoring), or explicitly inform the LLM about your package structure (bad for communication efficiency).

### 👻 &nbsp; Mocking issues

By default, LLMs mock everything. Databases? Yes. External API calls? Also yes. Business layers, simple domain objects, pure utility functions? All mocked too. It took a fair amount of prompt tuning to get the model to instantiate plain domain objects instead of wrapping every single dependency in a mock.

```python
# instead of...
def setUp(self):
  self.user = User(
    id = UUID(int = 1),
    full_name = "Test User",
    telegram_username = "test_username",
    group = Group.standard,
    created_at = datetime.now().date(),
  )

# it would do...
def setUp(self):
  self.user = Mock()
```

Using a mocked `self.user` object immediately breaks downstream: [Pydantic models](https://pydantic.dev/docs/validation/latest/concepts/models/) validate field types internally, which fails on dates, UUIDs, and other structured properties. When you feed that error back to the LLM, its instinct is to mock deeper into the model's internals instead of creating a real instance. Usually this happens because it doesn't have the domain model definitions in context – yet instead of asking for them, the models I tested just plow ahead and guess.

### 🛜 &nbsp; Networking in tests

Finally, watch out for unmocked network calls. Every so often, the model forgets to patch an external client, and your unit tests start hitting live APIs. If your API keys are already configured in your local environment or CI runner, those calls succeed silently and rack up both latency and real API spend.

```python
# forgotten: @patch("features.ai_web_search.Perplexity")
def test_execute_successful(self):
  mock_llm = MagicMock()
  mock_llm.invoke.return_value = AIMessage("response")
  # forgotten: mock_perplexity.return_value ...
  search = AIWebSearch(self.id, "query", self.mock_dao)
  result = search.execute() # whoops, calls the API
  self.assertEqual(result.content, "response")
```

I only caught this because the suite slowed down unexpectedly. Hundreds of tests normally finish in ~2 seconds, and suddenly they were taking 4–5 seconds. Since most developers keep working credentials on the same machine where they run tests, it's an easy bug to miss until your bill or test runtime gives it away.

{:refdef: style="text-align: center;"}
![Mind Blown](/images/posts/mind-blown.png)
{: refdef}

---

## Closing thoughts

Building the first version of Abot had its share of breakthroughs and frustrating dead ends – the usual reality of shipping software, just moving much faster. Even finishing this post involved the same loop: using an LLM to help edit an article about an agent that helps write its own code and suggest its own features.

Past the novelty, the real takeaway for me is how much the workflow itself has shifted. AI coding tools have already moved well beyond line-by-line autocomplete into genuine engineering collaboration, provided you stay disciplined about architecture, review, and verification. Will LLMs plateau after another generation or two of transformers? Maybe. Even if they do, the tools we already have change how quickly a small team – or one person – can explore ideas and ship working systems.

If you haven't spent serious time building a real project with AI coding assistants yet, it's worth trying. Pay attention to where they speed you up, where they quietly introduce fragility, and how you keep ownership of your code and your tools.

> This AI Agent Writes Its Own Story

{:refdef: style="text-align: center;"}
![Engineering](/images/posts/binary-head.png)
{: refdef}
