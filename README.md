# Bubble Connector

Researchers have various pieces of knowledge pile up which never sees the light of day (notes, drafts, unpublished data, current thoughts on a problem, and unrefined bright ideas). Some of this information might be useful to others, who are meanwhile sitting on a similar pile of knowledge. This template (which is mostly a prompt) allows creating an automated personal feed to share your important knowledge.

We think everybody would benefit a lot if this invisible passive knowledge could flow freely. We have written about this in the context of [AI Safety Research on LessWrong](https://www.lesswrong.com/posts/7QCxReTkKiZNRs4xr/collaboration-in-ai-safety-research-ought-to-be-a-solved). People's agents are often involved in the context and details of their projects, and if these are intended as open source (many of them are), then letting your agent share this knowledge via a personal feed could really benefit collaboration. Others can then import your feed and their agent can filter for relevant collaboration chances or new information.

| A feed might contain                                                                                                                                   | An import might help                                                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| - what you are doing<br>- an idea you won't pursue<br>- a blocker<br>- an experiment that failed<br>- a useful solution<br>- a chance to collaborate | - find people doing similar things<br>- find new ideas<br>- help others find solutions<br>- pick up an idea someone abandoned<br>- overcoming a blocker<br>- a chance to collaborate |

Your agent can draft feeds from your notes and the conversations with it. You define which info should be included and stay in control by reviewing the list of feed items. It does not need to be polished and is actually intended to be AI generated to save you time.
The Bubble Connector is a repo folder you feed to and other people can follow that feed.

Only people to who you give access can read this feed, unless you decide to make it fully public, such as this example: https://github.com/GunnarZarncke/knowledge-tsa

The powerful idea is that AI agents can constantly check feeds of everyone you subscribed to and find connections or useful insights for your own work. This works as read only and nothing is written to your own repo. When we describe all this we have AI safety researchers in mind, although the mechanism is the same for any project.

![Bubble connector: private repos, published folders, and exchange repos between collaborators.](docs/bubble-connector-diagram.png)

## Get started

We assume here that you already have a Git repository, although your agent will also know how to set one up from scratch if you don't. The easiest way to get started is to share the link to this repo with your agent.

If all you want is to read somebody else's feed, then you can manage without the script, because it is enough to add their repository to yours as a submodule:

```bash
git submodule add -b main <feed-url> knowledge-import/<publisher>/<feed>
```

The account that appears in the URL is the publisher, and because the repository is always named `knowledge-<feed>`, a feed such as `https://github.com/GunnarZarncke/knowledge-general` ends up at `knowledge-import/GunnarZarncke/general`.

For publishing you do need the script and the prompts inside your own repo, and you are free to choose how they get there (your coding agent will ask you for the details). You could **copy the script and adapt the prompts**, which means that you copy `bin/kx` into your project and then fit those parts of these instructions that you want into the agent instructions which the project already has. Another possibility is the **submodule**, where you add this repository as a submodule and run `bin/kx` from there, in which case you include the prompts in your own agent instructions or adapt them. You can also **fork and clone**, so that you fork this template and clone your fork, which makes this tree the whole repository and is handy above all when you are starting a new project or want to develop a variant of the bubble connector (please be careful never to open a pull request back to here if your fork holds private notes!). And if none of this suits you, feel free to go **custom** and do your own thing.

Whichever way you choose, a published feed always has the same shape, with **`feed.yaml`** (the metadata) at its root and next to it an `index.md` that holds **Usage** and **Forwarding**, followed by the collaboration notes which you chose. When you run `bin/kx publish`, it also stamps the **version** of the bubble connector into `feed.yaml`, which is either the release tag or the git blob hash of the script.

After that you open the project in an editor that has an agent built in and just chat with your agent, which will know how all of this works and what it should do when you ask it to save or share something, and in case you want to look up the commands in detail, you will find them in `KNOWLEDGE_EXCHANGE.md`, whereas the tests of the script itself run this way:

```bash
bash tests/kx_test.sh
```
