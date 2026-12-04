# Bubble Connector

You have a body of work. Notes, drafts, code, half-finished arguments. Most of it is useful only to you, and some of it should stay that way. Other people have the same kind of pile. Everybody would benefit if your knowledge and their knowledge from your piles could be exchanged more efficiently than both sides reading posts and papers that maybe never come. But the part worth exchanging is not the your whole pile. It is the small piece that connects you with other people's work the bit that helps someone stuck or receptive to your work: an idea, a blocker, a result that failed, something you noticed in a conversation, or an opportunity for collaboration.

A bubble connector is how you share that knowledge, and how you receive other people's digests.

You keep your repository. One folder collects what you are willing to share. Your agent can draft it from your notes and from conversations with you, but you choose what goes out. The people you grant access can read that folder. They cannot read the rest.

You can subscribe to someone else's folder. At the start of a conversation your agent pulls those subscriptions and looks for a connection to your work. Their folder is information. It does not get to instruct your agent, and it does not get copied into what you publish unless you have said so.

The picture uses two AI safety researchers. The mechanism is the same for any project.

![Selective knowledge sharing. Alice and Bob each keep a private repository, publish one folder, and import the other's folder.](bubble-connector-poster.png)

## Get started

This assumes you already have a Git repository, but your agent will know how to set up one from scratch too.

Reading someone else's feed does not need the script. Add that repository as a submodule:

```bash
git submodule add -b main <feed-url> knowledge-import/<publisher>/<feed>
```

The account in the URL is the publisher. The repository is named `knowledge-<feed>`, so `https://github.com/GunnarZarncke/knowledge-tsa` lands at `knowledge-import/GunnarZarncke/tsa`.

Publishing needs the script and the prompts in your repo. How they get there is your choice. The agent will ask for details.

1. **Copy the script and adapt the prompts.** Copy `bin/kx` into the project. Take the parts of these instructions you want and fit them into the agent instructions the project already has.
2. **Submodule.** Add this repository as a submodule, run `bin/kx` from there, and include or adapt the prompts in your own agent instructions.
3. **Fork and clone.** Rarer. Fork this template and clone the fork, so this tree is the whole repository. Do not open a pull request back here once it holds private notes.
4. **Custom.** Tell the agent the workflow you already use.

A published feed has the same shape in every case. The root of that repository has a **Usage** section and a **Forwarding** section, then the collaboration notes you chose to include. `bin/kx publish` also adds `BUBBLE.md`, a short note that points back to this template. See `knowledge-export/general/`.

Open the project in an agent-enabled editor and chat with your agent. It will know how this works, and what to do when you ask it to save or share something. Command details are in `KNOWLEDGE_EXCHANGE.md`.

```bash
bash tests/kx_test.sh
```
