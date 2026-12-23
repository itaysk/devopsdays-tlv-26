Yesterday I gave a talk at DevOpsDays Tel Aviv about "The registries of the agentic stack". I wanted to put a spotlight on the development experience through the lens of the registry, and how it leads to Pandra. Here’s the gist of it:

---
We used to call ourselves Node.js developers, Python developers, Ruby developers, and that told you quite a bit about how we worked. Each language came with a whole ecosystem of frameworks, libraries, package managers and tools.
These days, my development environment revolves around the coding agent, and it doesn't matter much which language it's using underneath. That’s where we as developers live now.

So what does our new development stack look like?
In the new stack, instead of a Node.js runtime, I have an LLM that (hopefully) follows my instructions. Instead of writing those instructions in TypeScript or JavaScript, I’ll write them in plain English. Skills play a similar role to libraries and modules - they help me organize and share my instructions. And when I want the model to interact with external resources, like query a database or send an email, I’ll give it an MCP server.

![Application and agent stacks compared](3.png)

There’s an extra phase that we tend to take for granted - to share or deploy my work I’d typically package the whole stack, runtime, frameworks, libraries and app code, into a container image that someone else can easily run.

```
$ docker run nginx
```

It’s quite magical how easy it is to share and deploy software with Docker. Few technologies have influenced my career as much as Docker.

But when Docker came out, much of the underlying technology already existed. Linux had namespaces and cgroups, and we even had systemd to make some of that functionality easier to use.

![Hacker News comment comparing Docker and systemd](5.png)

And still, Docker became transformational technology. I’d argue that Docker’s killer feature was the combination of the registry and the Docker image format. Someone could package an entire app with all its dependencies, push it there, and I could pull it with one command.

In my opinion, a registry and its packaging system are key to a good developer experience in any ecosystem. Since I’d like to have a good developer experience in this new stack too, let’s go find the registries of the agentic stack.

Starting with the model, where do I get my models? Usually from a provider like Anthropic, OpenAI, OpenRouter, etc. Let’s look at Amazon Bedrock, for example. They do the hard work of setting up the inference stack and tweaking each model. I don’t know how to do any of that stuff. I’m presented with a catalog. I can find my models, I can discover other models, and I can compare prices and benchmarks and whatnot. When I want to use a model, I just copy its name into my harness, and that’s it. I’m now using that model.

![Amazon Bedrock model usage dashboard](7.png)

If you think of a registry, probably the first thing that comes to mind is the basic ability to push and pull. Yet here I am, quite happy with my model “registry” even though I never had the weights or anything else transferred to my environment.

So my first lesson is that a registry isn’t about storage at all. We can have a good registry experience without a single push or pull.

![Docker Hub and model providers compared](8.png)

Let’s look at skills. Where did you get the last skill you installed? I’d bet it was from GitHub. Does that make GitHub the registry for skills? Well, it takes care of storage, push/pull, and even versioning and access control. These are all very important features that I would definitely expect my registry to provide, but not enough to claim that spot.

![The frontend-design skill on GitHub](9.png)

Here’s just one example - [skills.sh](https://skills.sh/) adds that catalog layer on top of GitHub and other sources. I can search for the same `frontend-design` skill and find an actionable result, even through an API.

![Installing frontend-design from skills.sh](10.png)

But the most important thing - if I want to use this skill, all I need to do is run one command.

```
$ npx skills add ...
```

I don’t need to know how this skill was designed or how my agent expects it to be installed. I just run the command and it works.

The lesson here is that the complete registry experience can be split between different providers.

![How GitHub and Vercel share registry features](11.png)

Moving on to the MCP layer, you can connect to an MCP server remotely or run it locally. Here’s an example from Grafana, which supports both options. Based on this, you should run `uvx mcp-grafana` to start their MCP server locally. It’s very common to see a `uvx` or `npx` command in official MCP installation guides.

![Remote and local Grafana MCP configurations](12.png)

Does that mean uv/PyPI is the registry for MCP servers? You already know the answer. Again, we do get storage, push/pull, versioning, access control and more, which are all very important features of a registry. But we can’t call PyPI the MCP registry because it doesn’t know anything about MCP servers.

As a matter of fact, there is something called the [official MCP Registry](https://registry.modelcontextprotocol.io/). I don't know anyone who uses it, we'll soon see why. I searched for Grafana and, sure enough, there it was.

![Grafana in the MCP Registry](13.png)

But it stops there. The registry doesn’t give me a convenient command to install this MCP server.

The lesson here is that a registry might have everything in place, but without a good client-side integration, it not very useful.

![Missing installation step for local and remote MCP servers](14.png)

This is what the registry experience looks like in our new development stack.

Now, I care about my tools. I always have. I’m one of those people who spend way too much time organizing their dotfiles and configuring their IDE and all that fun stuff. I wanted a better development environment for myself, and while I’m at it, why not for others? Or actually, why not with others? So we did.

![Pandra adds installation support across the stack](15.png)

We created [Pandra](https://pandra.io), an open source project that, first of all, helps me fix those gaps in the registry experience we just covered. I can install an MCP server from the MCP Registry. I can use the same tool to install a skill from GitHub. I can use the same tool to install it in other agents.
It can also manage other parts of my agent setup that don’t have a registry experience at all - like hooks, and instructions that I’d carry around in `AGENTS.md`. I can finally organize my agent configuration with the same level of attention I used to give my dotfiles.

But that’s just the beginning. If I can articulate my agent configuration, I can also share it, I can share agents. And that brings us back to the beginning of the talk - that `docker run` experience I wanted so badly.

![Pandra as an agent registry](16.png)
With Pandra, I create one file for an agent, for example, my team’s code reviewer. I add all the skills, MCP servers, hooks, instructions and more. A lockfile guarantees that every time it runs, I know exactly what's running. And I can share this agent with anyone on my team: `pandra run reviewer`, and it runs on their own coding agent, with their own subscription.

![Code reviewer configuration and run command](17.png)

Check it out at [pandra.io](https://pandra.io) and let us know what you think!
