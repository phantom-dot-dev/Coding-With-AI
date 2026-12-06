### Overviews:
This is a single module android app development workflow.

### Case study: 
Its a habit tracking app, that can be used to track your daily habits. 
- a list of habits, and you can mark them as done or not done. You can also add new habits. 
- a statistics screen (like a github commit tracker) with different shades of purple to represent different levels of completion over the days and weeks.
- a new habit creator screen with name, pickable icon and days to repeats the habit 
- a edit or delete habit screen

### Design Specs with Visual Guide:
This is the initial building block. Usually Supplied as a folder containing a `1. Markdown Design Specs`, `2. Visual Design Specs`, `3. font ttf files` and `4. Images and icons` (icons can be inside of the visual-design-html file with raw svg path)

- The Design spec (app_name_requirments.md):  markdown file is for detail textual specification of the app requirements and precise design information (ie, color, typography, layout, screens, functionality, what will and will not, etc). Use ai to generate this while asking ai for further question to project clarification. See `./app_requirments_markdown_template.md`

- Visual Design Specs (HTML live specs): This can be done through Figma or Penpots MCP connection. Or by converting the design to a plain html file with detailed visual instruction. MCP connection with the Figma/Penpot is better, but a html design guide can achieve closer to the MCP level by utilizing `HTML Live spec` (See design-in-depth.md file)


* Directory Structure for app's specs

```txt
Project (Root)
├── app
├── gradle
├── Specs
│   ├── Fonts
│       ├── <Font_Name>
|           ├── font1.ttf
│       ├── <Font_Name>
|           |── font2.ttf
│   ├── <App_name>-design-system-and-screens.html
|   |── <App_name>-design.md
|── ...
```

### System Prompt Creation (ie, `Claude.md`/`AGENTS.md` at root directory of the project):
This is the starting instruction point for the agent and are usually injected into every subsequent prompt. So keep it lite with only necessary information. ie
- where are the specs, design and resources/font located
- lazy load the relevant skills
- any additional info and instruction.

Creation (on Plan mode):
For claude, use `Claude.md` file at root directory of the project. Can be initiate with `claude` -> `/init` command. Or tell claude to generate all that for you will mentioning the requirements and asking for further question to make things clear.

Like, after all prompting with requirements (library/sdk to choose) and pointing to the `spec` directory, add this "Make sure to interview me here more about the project so you can create a super solid Claude.md file that is very light" 

After this claude can ask several questions, including
- about skills
- about Design mockups
- project structure, single-module or multi-module
- about testing, what testing approach or depend on supplied android-testing skills
- about design specs dark theme or both

* After asking, claude will generate a Claude.md file's content and ask for review (plan mode). Accept all or do manually editing the diff


### Building the Project & Agent Workflow & Context window:
Claude and all other coding harness has limited context window. So it's better to build the project steep by steep and clean the context when that part of the project (feature) is build.

- Check context usages with "/context"
- Clear context with "/clear"
- keep the context as summary with "/compact" 

1. Create the design system first
    - start with plan mode


### Building the actual project (after the agent.md)

Example prompt (plan mode): 1st. Building the project library/SDKs requirments

* "Read the project's requirments and interview me about which libraries and sdks to use. A lot of the information you can find on the skills storage. If there anything else, ask me which library you want to use for which specific case. So we can come up with a full setup with all libraries added to the version catalog and also added to our brild.gradle.kts file. So we can start building the project without worrying about the libraries."


For android project, the agent might ask for the following information to choose from

DB: Room or SQLDelight or Realm or Something else (type)
Date/Time: java.time or kotlinx-datetime or something else (type)
Serialization: kotlinx-serialization or manual/none or something else (type)

Extras: 
- Koin/Navigation/ViewModel/Room | 
- Splash Screen API (androidx.core.splashscreen for themed splash screen) | 
- Timber for logging/debugging | 
- LeakCanary for leak detection | something else (type)

Apply the plan mode suggestion, check android studio's suggestion with updated library version, apply those and build the project manually on the android studio.


### Building the design system in code (Phase 2):
Start with plan mode, and prompt like

* "Create a plna for setting up the design system for this app, which involve colors, typography <font-1> and <font-2> and linking everything together in a single dark theme Material 3 theme object. Also ask me further question to clarify this."

Anser questions if asked, read the planned output, change/edit, and apply the changes and check the committed output if everything is done correctly.

If there's some garbage code written by the agent, fix immediately and never keep buggy code for future fix. If the buggy code piles up, it will be harder to debug in the future. Write specific follow-up fixing prompt like


* "All good, except I notice some code at <line-or-function-name> are not doing the expected thing, fix it by <little-in-depth-instruction>"

Check again if that fixed and move to the next steep.


### Phase 3 (Code the domain layer):
The `domain layer` is the inner most layer for any given project, and all UI elements depends on this through ViewModel layer.

* domain layer : an optional middle layer between the UI (presentation = UI + ViewModel) layer and the data layer that encapsulates business logic and reusable rules. Domain layer is organized using single purpose use case (or interaction)

### Check the dependency (gradle):
After implementing the plan mode, check if all dependencies are in there and all are with the latest/supported version. Android studio will highlight automatically


* Initial Project Planning:
- When starting a project, we can chat with a agent to create all step by step guide and also discuss about different libraries/sdks/dependencies that will help building the project.

* Check: How to load and use skills for different harness

