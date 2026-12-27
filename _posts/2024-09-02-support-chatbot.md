---
title: "Support Chatbot: From Prototype to In-App Assistant"
preview: "An AI assistant that answers nTop questions from our real docs, with a link to the source every time."
cover: /assets/img/cover-placeholder.svg
tags:
  - AI
  - Support
  - Product
---
People using nTop, the engineering design software I support, often have questions our docs already answer. This prototype tested whether an AI assistant could get them to that answer faster, without making things up. It was also how I learned what these assistants can and can't do.

## The problem

nTop has a lot of documentation: a support knowledge base full of articles, and a Learn platform with tutorials. If someone wants to know how to make a gyroid lattice or which file formats are supported, they have to dig through both or open a ticket.

The answer usually exists. Finding it is the hard part.

## What it had to get right

A wrong answer that sounds confident is worse than no answer, especially for engineers. An AI model on its own hasn't seen our support articles, so it can easily give you one. That set the requirements:

1. **Answer only from our real docs.** The assistant finds the relevant sections first, then answers using only those. It's the difference between asking someone from memory and asking them with the manual open.
2. **Show the source every time.** People should be able to check the answer themselves.
3. **Be cheap enough to run.** A good prototype that costs too much to use isn't an option.

## Decisions and tradeoffs

**Build or buy?** I compared the prototype with SiteGPT, an off-the-shelf tool. I ran 5 representative questions and had a stronger model score both for accuracy and completeness. Five questions is a small sample, enough to guide a prototype but not to prove much.

**A small model over a big one.** GPT-4o-mini kept a typical question between $0.00003 and $0.00032. Since answers come from the docs, finding the right section mattered more than having the smartest model.

**Log every conversation.** I saved each question, answer, source, cost, and response time. It turned out to be the most useful thing I built, because it showed where the assistant was pulling the wrong content.

## What I learned

- **Finding the right docs is everything.** If the wrong sections come back, the answer is wrong, no matter how good the model is.
- **Trust comes from the source link.** Without it, people get answers they can't check.
- **Know where it works.** It does well on direct, factual questions the docs already cover clearly. That's a narrower promise than "ask me anything," and a more honest one.
- **Test with more questions, sooner.** Five was enough to start. Next time I'd build a larger set from real tickets.

## Where it ended up

This prototype grew into **nTop Assistant**, the in-app assistant nTop users have today, now answering from our docs through a docs MCP server. The [knowledge-base sync](/projects/knowledge-base-sync/) covers the groundwork of getting all that content into one place.

## Under the hood

**Gathering the docs.** I pulled everything from nTop Support and nTop Learn and converted it to Markdown. Each file got a small header with its title and original URL. That URL ended up mattering a lot, because it's how the chatbot shows a source link with every answer.

**Splitting it into chunks.** You can't drop whole documents into a vector database. They need to be broken into smaller pieces. I split first by headings, so sections stayed together, then capped each piece at about 1,000 characters with a 200-character overlap so nothing important got cut off at a boundary. That turned 1,212 documents into 6,090 chunks in about 32 seconds, which was much faster than I expected.

**Turning text into vectors.** Each chunk went through OpenAI's `text-embedding-3-small` model, which turns text into a list of numbers that captures its meaning. Similar ideas end up close together. Those vectors live in Chroma, an open-source vector database. Each chunk's ID is a hash of its content, so re-running the import doesn't create duplicates.

**Answering a question.** In the Streamlit app, your question gets turned into a vector the same way. Chroma finds the 3 closest chunks, and those go to the model with a prompt that says, in short: answer based *only* on this context. That one instruction is what keeps it from inventing things.

| Part | Tool |
|------|------|
| Web app | Streamlit |
| Model | GPT-4o-mini |
| Embeddings | text-embedding-3-small |
| Vector database | Chroma |
| Orchestration | LangChain |
| Docs format | Markdown with a small metadata header |
