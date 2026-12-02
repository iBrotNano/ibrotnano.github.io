---
title: Agentic Coding WTF
date: 2026-12-02 23:11:00 +0200
categories: [ai, agentic coding, coding, development, opencode, agents, skills, commands]
---

I am currently exploring the concept of agentic coding and trying to understand its implications and applications. I am using OpenCode as my open source sidekick. It might be a good choice for you, if you want to experiment with agentic coding yourself and don't want to pay money for a commercial solution at the moment. With OpenCode you can learn the concepts, too.

Reference the [docs](https://opencode.ai/docs/) as the primary source for understanding how to use OpenCode effectively. What I want to describe here are just the basic concepts you might need to know, to leverage the power of agentic coding with OpenCode and any other coding agent.

You have 5 components you can use to let your agent work effectively and resharpen your workflow:

1. The Prompt
2. Skills
3. Agents
4. Commands
5. Plugins

## The Prompt

When you open OpenCode you already will see it. A prompt you know from any other chat AI interface. Here it is meant to tell the model what you want it to do for you. The better and more precise your prompt, the more effectively your agent can assist you. Maybe nothing you for you.

## Skills

Skills are the next step. If you have defined a really good prompt, and want to use it often, than make a skill out of it. A skill is nothing more than a folder or file OpenCode can find. [Skills | OpenCode](https://opencode.ai/docs/skills/) tells you where you can place your own skills.

In that folder you can create a markdown file with your prompt. Thats basically it. Now you can reference your skill by `@skill-name` in your OpenCode prompt or in other skills, agents or commands.

Congratulations! You have taught OpenCode something new.

## Agents

Think about skills as what can be done. Agents describe who can do something. Like skills it is just another markdown file in a folder. [Agents | OpenCode](https://opencode.ai/docs/agents/)

Describe what the agents task is. It can be a reviewer, an architect, a tester or any other role you want to define. Describe what the agent should focus on and how it should approach its tasks. Don't forget to use the skills already defined. Reference them with `@skill-name` and compose them to a nice little coworker for specific tasks.

## Commands

Commands are actions you can start in OpenCodes prompt with the `/command-name` syntax. They allow you to trigger specific functionalities or workflows defined in your OpenCode setup. You can write your own by defining an agent and you can pass arguments to them.

For example, if you have an agent that reviews code, you could create a command `/review` that triggers this agent and passes the necessary arguments, like the file or code snippet to review. Commands help streamline your workflow and make it easier to interact with your agents and skills efficiently.

## Plugins

Plugins extend the functionality of OpenCode beyond what is available by default. They can provide integrations with external tools, additional commands, or new capabilities for your agents and skills. You can find and install plugins from the OpenCode plugin repository, or create your own if you have specific needs.

By combining prompts, skills, agents, commands, and plugins, you can create a highly customized and efficient agentic coding environment tailored to your workflow. Have fun.