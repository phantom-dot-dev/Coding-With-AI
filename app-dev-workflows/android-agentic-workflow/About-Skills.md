### What is an Agent:
`Agent = LLM Model + Harness` or `Agent = LLM model + Harness + additional data or knowledge`

On its own, an LLM is just a stateless text-in, text-out prediction engine. It cannot run code, read files, remember things across sessions, or take real-world actions. The harness (sometimes called scaffolding, ie, claude, opencode, etc) is every piece of code, infrastructure, and logic wrapped around that model to turn its reasoning into actual work.

### skills 101:
Skills are just reusable prompts, those are revised and optimized for the given tasks. Skill files give AI agents specialized procedural knowledge, workflows, and optional scripts or reference for a specific workflow. 

Instead of providing the agent a fresh prompt each time with the precise instruction, skills provide pre-built instruction set per task, so agent can pick on-demand.

* "skills package domain rules and repeatable steps once and reuse them across compatible agents instead of copy-pasting prompts"


### Storing Skills:
Each `SKILL.md` file is stored on it's owned named folder inside a project-level or global (user-level) `skills` directory.

- Project-level, this can be `.agents/skills/<skill-name>/SKILL.md`

- Global-level, these are tool/harness specific, for claude, its `~/.claude/skills/<skill-name>/SKILL.md`

* Put skills in a project folder when you want them tied to a repo and shared via Git, and in a global folder under your home directory (~) when you want personal workflows available across all projects.


### Skills Folder, File and Content Structure:
Skill Folder - folder containing a `SKILL.md` (required) file should have unique matching folder name with the `name` front-matter in the `SKILL.md` file. The folder/directory can also have some optional sub-directories and files. 

* `SKILL.md` file structure

The main file containing the reusable instruction is named `SKILL.md` by convention. Skills are written in Markdown format, as it's mostly pain text with some minimal formatting for headings, tables, etc. Markdown files are easier to digest for ai agents.

It has 2 parts by structure, `Front-matter` and `Body`

* Front-matter:  text content at the beginning of a book before the main text or the first chapter starts

1. front-matter: contains `name` and `description`, so the agent knows what the skill does and when it applies. `name` & `description` are mandatory & can contain optional information like, `author`, `version`
2. Body: the actual step by step instruction to the specific task mentioned in the `description`

The Skill directory can also contain some optional subdirectories, along with the required `SKILL.md` file, containing
- `Scripts/` contains executable commands regarding the task
- `Reference/` contains additional information/docs for the task
- `assets/` contains static resources, ie, templates, data files

### How agents load skills:
Agent doesn't read all contents of thousands of skills defined in the agent's skill directory. Rather it usages "Progressive Disclosure" to load and use the skill through 3 different phases

1st phase (initial indexing meta data table): Agents reads all meta data (name and description) regarding all skills and keep it as indexed table. And the agents decides which to use for what for a given task based on the meta data. Hence, precise model descriptions is very important.

2nd phase (Lazy Body read): When an agent wants to do something, it searches through all the stored skills meta data and decides which SKILL.md file's body it needs to read to get the instruction. 

3rd phase (Lazy optional directory read): After reading the body, if the agent need more info instructed from the body itself, agent go and search for that inside of the optional resources directory (mentioned earlier).

### Agent Knowledge (Big Picture):
Besides the frozen/trined model as agent (model + harness) itself, an agent can enhance its knowledge using several different ways


- MCP (tool access): allowed agent (model+harness) to seek for additional knowledge/tooling-info through external API access. But the agent needs to be instructed to use/reach to a specific tool through a specific MCP connection. Also the agent doesn't know what to do with the info gathered through MCP. Skills or prompts do that.

- RAG (Factual Knowledge): way to provide additional contextual information to the agent from a database and supplied as chunks. It doesn't teach the model how to do something, Skills or prompts do that.

- Fine Tuning: enhancing a frozen/trained model by retraining with additional information. baked new specific knowledge into frozen modes weight and create a new fine tuned model. But, it expressive, time consuming and if the instructions get updates, the models needs to be fine tuned again.

- Skills (Procedural/Steep-by-steep instruction, Reusable): provide specific detailed instruction for a specific task. Skills can also call MCP or RAG, as it provide steep by steep instruction to the agent, what/how to do something.


### Standard Specification for skill definition and cautions:
`agentskills.io` provide general specification for skill definition, and on MIT licensing.

Cautions for pulling skills:
When the skills are pulled from a bad source, it can have `Prompt Injection`, `Tool Poisoning`, `Malware`, etc. Executing those can create serious security vulnerability.
