# GH-300 study bank

60 original questions. Status `ai-checked`: written by AI from the cited page, not yet reviewed by a person.

### GH300-S-001
Domain: Use GitHub Copilot responsibly
Objective: 1.1
Select: 1
Q: A team finds that Copilot Chat explains concepts poorly to developers who use screen readers, because answers depend on visual layout. Which responsible AI principle is most directly at stake?
A. Accountability
B. Inclusiveness
C. Reliability and safety
D. Transparency
Answer: B
Why: Inclusiveness asks that AI work for people of all abilities. Accountability concerns who answers for the system, transparency concerns understanding it and reliability concerns consistent, safe behaviour.
Source: https://learn.microsoft.com/en-us/training/modules/responsible-ai-with-github-copilot/3-six-principles-of-responsible-ai, section "Microsoft and GitHub's six principles of responsible AI"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-002
Domain: Use GitHub Copilot responsibly
Objective: 1.1
Select: 1
Q: A lead states that whoever merges AI-assisted code answers for its behaviour, exactly as for hand-written code. Which principle does this express?
A. Privacy and security
B. Fairness
C. Inclusiveness
D. Accountability
Answer: D
Why: Accountability keeps people responsible for what AI-based work does. Fairness is about equal treatment, inclusiveness about reaching everyone and privacy about protecting data.
Source: https://learn.microsoft.com/en-us/training/modules/responsible-ai-with-github-copilot/3-six-principles-of-responsible-ai, section "Microsoft and GitHub's six principles of responsible AI"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-003
Domain: Use GitHub Copilot responsibly
Objective: 1.1
Select: 1
Q: An assistant used to screen job applications rates similar candidates differently depending on their neighbourhood. Which principle is violated?
A. Fairness
B. Accountability
C. Privacy and security
D. Transparency
Answer: A
Why: Similar people should receive similar treatment. The other principles may matter, but the described harm is unequal outcomes.
Source: https://learn.microsoft.com/en-us/training/modules/responsible-ai-with-github-copilot/3-six-principles-of-responsible-ai, section "Microsoft and GitHub's six principles of responsible AI"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-004
Domain: Use GitHub Copilot responsibly
Objective: 1.1
Select: 1
Q: Which statement best describes how programming language affects the quality of Copilot Chat suggestions?
A. It depends only on how many files of that language are open in the editor
B. It is higher for newer languages because their examples are more recent
C. It depends on the volume and diversity of training data for that language
D. It is identical for every language once the extension has been configured
Answer: C
Why: Well-represented languages get better help. Configuration does not equalise them, open files add context but not training, and recent languages usually have less data.
Source: https://docs.github.com/en/copilot/responsible-use/chat, section "7. Limitations"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-005
Domain: Use GitHub Copilot responsibly
Objective: 1.1
Select: 2
Q: Which TWO are limitations GitHub documents for Copilot Chat? (Choose two.)
A. It only answers when the whole repository fits in one prompt
B. It can produce code that looks valid but does not reflect the developer's intent
C. It refuses to answer whenever a repository has no automated tests
D. It can reproduce biases and errors present in its training data
E. It cannot produce any code in languages that are not statically typed
Answer: B, D
Why: Inaccurate code and inherited bias are documented limits. Tests, static typing and fitting a whole repository are not requirements.
Source: https://docs.github.com/en/copilot/responsible-use/chat, section "7. Limitations"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-006
Domain: Use GitHub Copilot responsibly
Objective: 1.1
Select: 1
Q: A team wants to stop human review of pull requests because Copilot code review is enabled. What is the best response?
A. Agree for internal tools, where false positives are not possible
B. Replace human review with two Copilot reviews of the same change
C. Keep human review, using Copilot code review as a supplement to it
D. Agree, since Copilot code review finds every problem in small changes
Answer: C
Why: It can miss problems and can flag things that are not there. A second automated pass has the same kind of limits.
Source: https://docs.github.com/en/copilot/responsible-use/agents, section "10. Best practices for deploying and adopting GitHub Copilot"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-007
Domain: Use GitHub Copilot responsibly
Objective: 1.2
Select: 1
Q: Copilot proposes a dense function that the developer does not fully understand. What should happen before it is merged?
A. The developer accepts it and waits to see whether users report a defect
B. The developer makes sure they understand it, asking Copilot to explain it if needed
C. The developer asks Copilot to shorten it until it looks easier to trust
D. The developer merges it as soon as the editor reports no syntax errors anywhere in that file
Answer: B
Why: Understanding comes first. A clean syntax check, waiting for incidents or a shorter version do not show what the code does.
Source: https://docs.github.com/en/copilot/get-started/best-practices, section "Check Copilot's work"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-008
Domain: Use GitHub Copilot responsibly
Objective: 1.2
Select: 1
Q: Which additional layer can automate part of the checking of AI-suggested code?
A. Automated tests and tooling such as linting and code scanning
B. Disabling suggestions for every file that already has tests
C. A longer prompt asking Copilot to promise that the code is correct
D. Accepting only the first suggestion offered for each function
Answer: A
Why: Tools add independent checks. Promises, taking the first suggestion or turning Copilot off where tests exist verify nothing.
Source: https://docs.github.com/en/copilot/get-started/best-practices, section "Check Copilot's work"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-009
Domain: Use GitHub Copilot responsibly
Objective: 1.2
Select: 1
Q: What does GitHub call the risk of users accepting incorrect or incomplete AI output because mistakes are hard to detect?
A. Prompt injection
B. Content exclusion
C. Underfitting
D. Overreliance
Answer: D
Why: Overreliance is the named risk and is countered by human review. The other terms describe a training problem, an access setting and an attack.
Source: https://docs.github.com/en/copilot/responsible-use/agents, section "10. Best practices for deploying and adopting GitHub Copilot"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-010
Domain: Use GitHub Copilot responsibly
Objective: 1.2
Select: 1
Q: A developer asks Copilot Chat to check a module for vulnerabilities and it reports none. How should this result be treated?
A. As a reason to remove code scanning from the pipeline for this module
B. As proof that the module is secure enough to deploy without other checks
C. As a partial check, still running code scanning for a more thorough analysis
D. As meaningless, since Copilot Chat is not able to detect even the most common kinds of vulnerability
Answer: C
Why: Chat helps find common issues but is not comprehensive. It is neither proof of safety nor useless.
Source: https://docs.github.com/en/copilot/tutorials/copilot-cookbook/analyze-security/find-vulnerabilities, section "Finding existing vulnerabilities in code"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-011
Domain: Use GitHub Copilot responsibly
Objective: 1.2
Select: 1
Q: Copilot proposes a shell command that deletes a directory. Who is responsible for the outcome if the developer runs it?
A. Nobody, because suggestions are marked as experimental by default
B. The model provider, because the command was generated by its model
C. Copilot, because it includes fail-safes that block destructive commands
D. The developer, who must check what the command does before running it
Answer: D
Why: Fail-safes exist but do not remove the risk or move the responsibility away from the person who runs the command.
Source: https://docs.github.com/en/copilot/responsible-use/chat, section "7. Limitations"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-012
Domain: Use GitHub Copilot features
Objective: 2.1
Select: 1
Q: A developer has a class open in the IDE and wants Copilot Chat to generate unit tests for it with one command. Which command fits?
A. /tests
B. /help
C. /clear
D. /explain
Answer: A
Why: /tests generates unit tests. /explain describes code, /clear resets the chat and /help shows usage.
Source: https://docs.github.com/en/copilot/tutorials/write-tests, section "Slash command"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-013
Domain: Use GitHub Copilot features
Objective: 2.1
Select: 1
Q: In Copilot CLI, how do you attach a repository file to a prompt?
A. Type /login followed by the path to the file
B. Type @ followed by the path to the file
C. Type ? followed by the path to the file
D. Type ! followed by the path to the file
Answer: B
Why: @path adds the file as context. ! runs a shell command, ? shows help and /login authenticates.
Source: https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-engineering, section "Provide relevant context"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-014
Domain: Use GitHub Copilot features
Objective: 2.1
Select: 2
Q: Which TWO effects does excluding a file through content exclusion have? (Choose two.)
A. Inline suggestions are not available in that file
B. The file is removed from the Git repository
C. The file is encrypted before it is committed
D. Other users lose read access to the file on GitHub
E. Copilot code review does not review that file
Answer: A, E
Why: Exclusion limits what Copilot uses. It does not change the repository, permissions or storage.
Source: https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion, section "About content exclusion for Copilot"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-015
Domain: Use GitHub Copilot features
Objective: 2.2
Select: 1
Q: A developer wants to install Copilot CLI with npm. Which prerequisite applies to that method?
A. A self-hosted Actions runner
B. Docker Desktop running
C. Node.js 22 or later
D. Python 3.12 or later
Answer: C
Why: The npm package needs Node.js 22 or later. Python, Docker and runners are not installation requirements.
Source: https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli, section "Installing with npm (all platforms)"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-016
Domain: Use GitHub Copilot features
Objective: 2.2
Select: 1
Q: Which command runs a single prompt with Copilot CLI from a script, without opening an interactive session?
A. copilot --cloud "Explain this file"
B. copilot --resume "Explain this file"
C. copilot --continue "Explain this file"
D. copilot -p "Explain this file"
Answer: D
Why: -p passes a prompt directly. --resume and --continue reopen sessions and --cloud starts a session in a cloud sandbox.
Source: https://docs.github.com/en/copilot/how-tos/copilot-cli/automate-copilot-cli/run-cli-programmatically, section "Introduction"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-017
Domain: Use GitHub Copilot features
Objective: 2.2
Select: 1
Q: Copilot CLI is started with --allow-all and --deny-tool='shell(git push)'. What happens when the agent tries to push?
A. The CLI exits with a configuration error before the session starts
B. The push is denied, because deny rules take precedence over allow rules
C. The push runs after ten seconds unless the user presses Escape
D. The push runs, because --allow-all overrides every other option given
Answer: B
Why: Deny wins even with --allow-all. There is no timed approval and combining the options is valid.
Source: https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/allowing-tools, section "Allowing or denying permission for specific tools"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-018
Domain: Use GitHub Copilot features
Objective: 2.2
Select: 1
Q: During a long CLI session you want to free context space by summarising the history yourself. Which command do you use?
A. /compact
B. /usage
C. /cwd
D. /context
Answer: A
Why: /compact compresses history. /usage shows session statistics, /context shows token use and /cwd changes directory.
Source: https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/overview, section "Context management"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-019
Domain: Use GitHub Copilot features
Objective: 2.3
Select: 1
Q: What is the difference between a custom agent and a subagent?
A. A custom agent shares the main context window; a subagent has no context window of its own at all
B. A custom agent is a paid model; a subagent is the free model used as a fallback
C. A custom agent runs only on GitHub.com; a subagent runs only inside an IDE
D. A custom agent is a specialist's definition; a subagent does delegated work in its own context
Answer: D
Why: One is a profile, the other a running delegated worker with separate context. Neither is tied to one surface or to model pricing.
Source: https://docs.github.com/en/copilot/concepts/customizations/custom-agents, section "Custom agents and subagents"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-020
Domain: Use GitHub Copilot features
Objective: 2.3
Select: 1
Q: What is the Model Context Protocol (MCP)?
A. The protocol that encrypts prompts between the editor and GitHub
B. A file format used to store reusable prompts in a repository
C. An open standard for connecting AI applications to external tools and data
D. A GitHub setting that hides chosen files and folders of a repository from Copilot suggestions
Answer: C
Why: MCP connects tools and data. Hiding files is content exclusion, stored prompts are prompt files and transport encryption is HTTPS.
Source: https://docs.github.com/en/copilot/concepts/customizations/mcp, section "Overview of Model Context Protocol (MCP)"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-021
Domain: Use GitHub Copilot features
Objective: 2.3
Select: 1
Q: How do prompt files differ from custom instructions?
A. Prompt files are invoked for a specific interaction; instructions apply automatically in their scope
B. Prompt files apply to every request; instructions must be selected by hand each time
C. Prompt files are private to the user who wrote them; custom instructions cannot be shared with the rest of a team
D. Prompt files are written in JSON; instructions can only be written in YAML
Answer: A
Why: Invocation is the difference. Both are Markdown and both can live in the repository for the team.
Source: https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-files, section "Prompt files for GitHub Copilot"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-022
Domain: Use GitHub Copilot features
Objective: 2.3
Select: 1
Q: Where do repository-wide custom instructions live?
A. .vscode/instructions.json
B. .github/copilot-instructions.md
C. .github/agents/instructions.md
D. .github/workflows/copilot.yml
Answer: B
Why: That Markdown file applies to the whole repository. Workflows run automation, .vscode holds editor settings and .github/agents holds agent definitions.
Source: https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions, section "About repository custom instructions"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-023
Domain: Use GitHub Copilot features
Objective: 2.3
Select: 2
Q: Which TWO statements about Copilot Spaces are correct? (Choose two.)
A. They can hold only source files from a single repository
B. GitHub sources added to them stay frozen at the version first added
C. Users on Copilot Free can create and use them
D. They can never be shared with anyone but their creator
E. They organise context such as repositories, issues and notes for Copilot to use
Answer: C, E
Why: Spaces gather mixed context and are open to Free users. GitHub sources update as they change and spaces can be shared.
Source: https://docs.github.com/en/copilot/concepts/prompting-and-context/spaces, section "Who can use Spaces?"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-024
Domain: Use GitHub Copilot features
Objective: 2.3
Select: 1
Q: You want the best result from a Copilot pull request summary. What should you do with the description field first?
A. Paste the whole diff into it so that the summary has something to read
B. Fill in a complete draft of your own, which Copilot will then merge with the text that it generates
C. Start with it blank, because Copilot does not take existing content into account
D. Write the reviewers' names, which Copilot uses to set the level of detail
Answer: C
Why: Existing text is ignored, so it cannot be merged or used to tune the output.
Source: https://docs.github.com/en/copilot/how-tos/copilot-on-github/copilot-for-github-tasks/create-a-pr-summary, section "Generate a pull request summary"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-025
Domain: Use GitHub Copilot features
Objective: 2.3
Select: 1
Q: A developer wants a researched implementation plan to review before any code is changed. Which option fits?
A. The plan agent
B. Automatic code review
C. Inline suggestions
D. The /fix command
Answer: A
Why: Plan mode researches and drafts without editing. The others complete code, repair it or review changes already made.
Source: https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/use-copilot-agents/use-plan-mode, section "Introduction"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-026
Domain: Use GitHub Copilot features
Objective: 2.4
Select: 2
Q: Which TWO facts about Copilot and the audit log are correct? (Choose two.)
A. It stores every accepted inline suggestion for one year
B. It records changes to settings and policies and licenses gained or lost
C. It keeps events without any time limit unless an owner deletes them
D. It does not include the prompts users send to Copilot locally
E. It can only be searched by downloading it as a spreadsheet
Answer: B, D
Why: It covers plan and agent activity, not local prompts. Events are kept for 180 days and are searchable on GitHub.
Source: https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/review-audit-logs, section "Reviewing audit logs for GitHub Copilot"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-027
Domain: Use GitHub Copilot features
Objective: 2.4
Select: 1
Q: Which audit log search shows all events related to the Copilot plan?
A. actor:prompt
B. action:copilot
C. repo:copilot
D. type:suggestion
Answer: B
Why: action:copilot filters plan events. The other terms are not the documented filter.
Source: https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/review-audit-logs, section "Searching audit log events"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-028
Domain: Use GitHub Copilot features
Objective: 2.4
Select: 1
Q: An administrator removes a user's seat through the REST API. What happens to the seat?
A. It is converted into a Copilot Free plan
B. It is deleted and billing stops that second
C. It moves automatically to the next user
D. It is set to pending cancellation
Answer: D
Why: The API marks the seat as pending cancellation. It is not reassigned or converted by this call.
Source: https://docs.github.com/en/rest/copilot/copilot-user-management, section "Remove users from the Copilot subscription for an organization"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-029
Domain: Understand GitHub Copilot data and architecture
Objective: 3.1
Select: 2
Q: Which TWO pieces of context can Copilot collect when building a prompt for a code suggestion? (Choose two.)
A. Information about adjacent open tabs
B. The history of the operating system clipboard
C. Code before and after the cursor
D. Every private repository of the organisation
E. The developer's saved browser passwords
Answer: A, C
Why: Context comes from the code around the cursor, the file and nearby tabs, not from credentials, unrelated repositories or the clipboard.
Source: https://learn.microsoft.com/en-us/training/modules/introduction-prompt-engineering-with-github-copilot/3-github-copilot-user-prompt-process-flow, section "1. Secure prompt transmission and context gathering"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-030
Domain: Understand GitHub Copilot data and architecture
Objective: 3.1
Select: 1
Q: What is one job of the proxy server that receives the prompt?
A. Blocking attempts to hack the prompt or make the system reveal how it generates code
B. Saving the prompt into the repository so that teammates can reuse it later
C. Choosing which developer in the organisation is best placed to review the suggestion before it is shown
D. Compiling the suggested code and running the project's tests before delivery
Answer: A
Why: The proxy filters traffic. It does not build, commit or assign reviews.
Source: https://learn.microsoft.com/en-us/training/modules/introduction-prompt-engineering-with-github-copilot/3-github-copilot-user-prompt-process-flow, section "2. Proxy filter"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-031
Domain: Understand GitHub Copilot data and architecture
Objective: 3.1
Select: 1
Q: Which statement about using interaction data to train models is correct?
A. Copilot Free data is never used for training under any circumstances
B. Only Copilot Business data is used, and only from private repositories
C. Copilot Business and Copilot Enterprise data is not used to train AI models
D. Data from every plan is used to train the models, and none of the plans offers a setting to turn that off
Answer: C
Why: Individual plans can be used unless the user opts out. Business and Enterprise data is not used.
Source: https://learn.microsoft.com/en-us/training/modules/introduction-prompt-engineering-with-github-copilot/4-github-copilot-data, section "Data handling for GitHub Copilot code suggestions"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-032
Domain: Understand GitHub Copilot data and architecture
Objective: 3.2
Select: 1
Q: In the outbound flow, what happens to a response that fails the checks applied to it?
A. It is queued for a human moderator
B. It is rewritten by the developer's editor
C. It is delivered with a warning banner
D. It is truncated or discarded
Answer: D
Why: Failing content does not reach the user as is. There is no banner, moderator queue or editor rewrite.
Source: https://learn.microsoft.com/en-us/training/modules/introduction-prompt-engineering-with-github-copilot/3-github-copilot-user-prompt-process-flow, section "5. Post-processing and response validation"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-033
Domain: Understand GitHub Copilot data and architecture
Objective: 3.2
Select: 1
Q: What is the context window?
A. The number of days for which GitHub keeps a conversation on its servers
B. The total amount of information the model can consider at one time, measured in tokens
C. The part of the editor window where chat answers, code suggestions and references are displayed to the user
D. The time the model is allowed to spend before it must return an answer
Answer: B
Why: It is a capacity in tokens, not a retention period, a user interface panel or a time limit.
Source: https://docs.github.com/en/copilot/concepts/prompting-and-context/context-management, section "About the context window"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-034
Domain: Understand GitHub Copilot data and architecture
Objective: 3.2
Select: 1
Q: What is a known consequence of compaction?
A. The original messages can be recovered by undoing it
B. Some fine detail from earlier in the session may be lost
C. Files edited during the session are restored to their state
D. The model's context window becomes permanently larger
Answer: B
Why: Compaction summarises. It does not enlarge the window, revert files or allow a completed compaction to be reversed.
Source: https://docs.github.com/en/copilot/concepts/prompting-and-context/context-management, section "What compaction does not preserve"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-035
Domain: Understand GitHub Copilot data and architecture
Objective: 3.2
Select: 1
Q: Which of these takes up context space even before you type your first message in an agentic session?
A. System instructions and the definitions of available tools
B. The full contents of every file in the repository
C. The billing history of the account
D. All conversations held in earlier sessions
Answer: A
Why: Instructions and tool schemas are always loaded. Files enter when read, and past sessions and billing are not loaded.
Source: https://docs.github.com/en/copilot/concepts/prompting-and-context/context-management, section "About the context window"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-036
Domain: Understand GitHub Copilot data and architecture
Objective: 3.2
Select: 1
Q: Which statement about large language models in Copilot is correct?
A. They look up each answer in a fixed database of approved code snippets
B. They are retrained on the code of your repository each time that you accept one of the suggestions shown
C. They generate context-aware suggestions, considering the current file and other open tabs
D. They only process natural language and pass code to a separate compiler
Answer: C
Why: Suggestions are generated from context. They are not database lookups, compiler output or instant retraining.
Source: https://learn.microsoft.com/en-us/training/modules/introduction-prompt-engineering-with-github-copilot/5-github-copilot-large-language-models, section "Role of LLMs in GitHub Copilot and prompting"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-037
Domain: Apply prompt engineering and context crafting
Objective: 4.1
Select: 1
Q: What are the "4 Ss" of prompt engineering?
A. Scope, style, syntax and semantics
B. Simple, secure, stable and structured
C. Search, select, suggest and submit
D. Single, specific, short and surround
Answer: D
Why: The four principles are single, specific, short and surround. The other lists are not the taught set.
Source: https://learn.microsoft.com/en-us/training/modules/introduction-prompt-engineering-with-github-copilot/2-prompt-engineering-foundations-best-practices, section "Principles of prompt engineering"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-038
Domain: Apply prompt engineering and context crafting
Objective: 4.1
Select: 1
Q: A developer gives Copilot several examples of input and expected greeting before asking for the function. Which technique is this?
A. Zero-shot
B. Fine-tuning
C. Few-shot
D. Role prompting
Answer: C
Why: Several examples make it few-shot. Zero-shot gives none, fine-tuning changes a model and role prompting assigns a persona.
Source: https://learn.microsoft.com/en-us/training/modules/introduction-prompt-engineering-with-github-copilot/2-prompt-engineering-foundations-best-practices, section "Few-shot learning"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-039
Domain: Apply prompt engineering and context crafting
Objective: 4.1
Select: 1
Q: "Act as a cybersecurity expert and create a password validation function." Which technique does this use?
A. Content exclusion
B. Chain compaction
C. Zero-shot retraining
D. Role prompting
Answer: D
Why: Assigning an expert persona is role prompting. It trains nothing and excludes nothing.
Source: https://learn.microsoft.com/en-us/training/modules/introduction-prompt-engineering-with-github-copilot/2-prompt-engineering-foundations-best-practices, section "Role prompting for specialized tasks"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-040
Domain: Apply prompt engineering and context crafting
Objective: 4.1
Select: 1
Q: Which ordering of a prompt follows GitHub's guidance?
A. The requirements in a second conversation, separate from the goal
B. A broad description of the goal first, followed by the specific requirements
C. One very long sentence that mixes the goal with every requirement at once
D. A list of edge cases first, with the goal of the task left for the model to infer
Answer: B
Why: Goal first, then requirements. Leaving the goal out, merging everything or splitting conversations loses clarity.
Source: https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-engineering, section "Start general, then get specific"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-041
Domain: Apply prompt engineering and context crafting
Objective: 4.1
Select: 1
Q: A developer asks "what does this do?" with several files open and gets an unhelpful answer. What is the best fix?
A. Name the thing meant, such as the specific function or the last response
B. Ask Copilot to remember that it must always answer this kind of question correctly and in full
C. Repeat the same question several times until a better answer appears
D. Open more unrelated files so that Copilot has more to choose from
Answer: A
Why: "This" is ambiguous. Repetition, unrelated files and meta-instructions do not say what is meant.
Source: https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-engineering, section "Avoid ambiguity"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-042
Domain: Apply prompt engineering and context crafting
Objective: 4.2
Select: 1
Q: A chat has grown very long across several features and costs are rising. What is a recommended practice when starting a new feature?
A. Switch off the editor so that the history is compressed
B. Start fresh with only the essential details for that feature
C. Keep the whole history so that nothing is ever left out
D. Paste all earlier answers again at the top of each prompt
Answer: B
Why: Focused context is cheaper and clearer. Keeping or repeating everything does the opposite.
Source: https://learn.microsoft.com/en-us/training/modules/introduction-prompt-engineering-with-github-copilot/2-prompt-engineering-foundations-best-practices, section "Chain prompting and managing chat history"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-043
Domain: Apply prompt engineering and context crafting
Objective: 4.2
Select: 1
Q: How can writing unit tests first help when prompting for a new function?
A. The tests act as examples from which Copilot can write the function
B. The tests prevent Copilot from seeing the rest of the workspace
C. The tests replace the need to review the generated function
D. The tests force Copilot to use a different programming language
Answer: A
Why: Tests express expected behaviour. They do not restrict context, remove review or change the language.
Source: https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-engineering, section "Give examples"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-044
Domain: Apply prompt engineering and context crafting
Objective: 4.2
Select: 1
Q: Copilot's first answer is close but not what was needed. What does the guidance recommend?
A. Accept it as it is, since later attempts are always worse
B. Report it as a content filtering failure to the administrator
C. Refine the prompt with more detail and examples and try again
D. Abandon Copilot for that file and write everything by hand
Answer: C
Why: Iteration is expected. A first imperfect answer is not a reason to give up, accept it or escalate.
Source: https://learn.microsoft.com/en-us/training/modules/introduction-prompt-engineering-with-github-copilot/2-prompt-engineering-foundations-best-practices, section "Assert and iterate"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-045
Domain: Improve developer productivity with GitHub Copilot
Objective: 5.1
Select: 1
Q: You ask Copilot to build a word search puzzle generator in one prompt and get a tangled result. What should you try?
A. Ask again in capital letters so that Copilot gives it more weight
B. Close the files that define the data the generator uses
C. Remove all requirements so that Copilot has more freedom
D. Break the work into small functions and ask for them one at a time
Answer: D
Why: Small steps give better results. Emphasis, dropping requirements or hiding relevant files do not.
Source: https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-engineering, section "Break complex tasks into simpler tasks"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-046
Domain: Improve developer productivity with GitHub Copilot
Objective: 5.1
Select: 1
Q: A team wants a Perl script rewritten in TypeScript. Which instruction matters most in the prompt?
A. That Copilot should translate only the parts it considers important and leave the rest of the script out
B. That the new script must keep the same functionality and output as the original
C. That the original script should be deleted before the request is made
D. That the new script should be as short as possible even if behaviour changes
Answer: B
Why: A translation must preserve behaviour. Brevity at the cost of behaviour or deleting the source defeats it.
Source: https://docs.github.com/en/copilot/tutorials/copilot-cookbook/refactor-code/translate-code, section "Example prompt"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-047
Domain: Improve developer productivity with GitHub Copilot
Objective: 5.1
Select: 1
Q: In a gradual rewrite of a legacy app with Copilot automations, which safeguard fits GitHub's tutorial?
A. Existing tests run on each pull request and a person reviews and merges each piece
B. The whole app is rewritten in one pull request and merged when it compiles
C. Failing end-to-end tests are removed or skipped so that each new piece can be merged without any delay
D. The automation approves and merges its own pull requests once a day
Answer: A
Why: Small tested pieces with human review keep the rewrite safe. The alternatives remove the checks.
Source: https://docs.github.com/en/copilot/tutorials/automate-workflows/modernize-legacy-code, section "Rewrite a large app in a new language with AI"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-048
Domain: Improve developer productivity with GitHub Copilot
Objective: 5.1
Select: 1
Q: For which task are inline suggestions a better fit than Copilot Chat?
A. Reviewing your code while acting as a senior developer
B. Answering questions about code in natural language
C. Generating large sections of code and iterating on them
D. Completing variable names and functions as you write them
Answer: D
Why: Inline suggestions complete as you type. The other three are conversational tasks suited to Chat.
Source: https://docs.github.com/en/copilot/get-started/best-practices, section "Choose the right Copilot tool for the job"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-049
Domain: Improve developer productivity with GitHub Copilot
Objective: 5.2
Select: 1
Q: You want new tests to follow the project's existing testing framework. What helps most?
A. Closing every other file before asking for the tests
B. Asking for tests without naming the code to be tested
C. Opening one or more existing test files in adjacent tabs
D. Deleting the old tests so that they do not influence Copilot
Answer: C
Why: Open test files show the framework and style. Removing them takes that context away.
Source: https://docs.github.com/en/copilot/tutorials/write-tests, section "Slash command"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-050
Domain: Improve developer productivity with GitHub Copilot
Objective: 5.2
Select: 1
Q: When writing integration tests for a class that calls a notification service, what does the tutorial use to avoid real connections?
A. Comments that describe the service
B. Mocks that stand in for the service
C. A production account for the service
D. A longer timeout on the real call
Answer: B
Why: Mocks simulate the dependency and allow verification. The other options still need the real service or test nothing.
Source: https://docs.github.com/en/copilot/tutorials/write-tests, section "Writing integration tests with Copilot"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-051
Domain: Improve developer productivity with GitHub Copilot
Objective: 5.2
Select: 1
Q: Which prompt is most likely to produce tests that cover edge cases?
A. Write tests for this class covering edge cases, exception handling and data validation
B. Write tests for this class as quickly as possible
C. Write tests for this class
D. Write one test showing that an object of the class can be created without raising any error and nothing more than that
Answer: A
Why: Naming the scenarios widens coverage. The vague, single-test and speed-focused prompts do not ask for them.
Source: https://docs.github.com/en/copilot/tutorials/write-tests, section "Generating unit tests with Copilot Chat"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-052
Domain: Improve developer productivity with GitHub Copilot
Objective: 5.2
Select: 1
Q: Code assigns a user's search text to innerHTML. What kind of fix would Copilot be expected to suggest?
A. Add a comment warning that the input may be unsafe
B. Convert the input to upper case before assigning it
C. Use textContent so the input is not interpreted as markup
D. Move the same assignment into a separate function
Answer: C
Why: textContent prevents cross-site scripting. Changing case, moving code or commenting leaves the flaw.
Source: https://docs.github.com/en/copilot/tutorials/copilot-cookbook/analyze-security/find-vulnerabilities, section "Example response"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-053
Domain: Configure privacy, content exclusions, and safeguards
Objective: 6.1
Select: 2
Q: Who can configure content exclusion? (Choose two.)
A. Repository administrators
B. Any user with read access to a repository
C. Any member with a Copilot seat
D. Organization owners
E. External contributors who open a pull request
Answer: A, D
Why: Only administrators and owners set exclusions. Readers, contributors and ordinary seat holders cannot.
Source: https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion, section "Who can configure content exclusion"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-054
Domain: Configure privacy, content exclusions, and safeguards
Objective: 6.1
Select: 1
Q: An exclusion was added but an already open VS Code window still suggests code in the file. What is the most likely explanation?
A. Exclusions never apply to Visual Studio Code, because they are honoured only by the other supported IDEs
B. Exclusions apply only to files created after the rule was saved
C. The developer must delete and clone the repository again
D. The change can take up to 30 minutes to apply unless the window is reloaded
Answer: D
Why: Settings are cached and can be reloaded. Exclusion covers existing files, supports VS Code and needs no new clone.
Source: https://docs.github.com/en/copilot/how-tos/configure-content-exclusion/exclude-content-from-copilot, section "Propagate content exclusion changes to your IDE"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-055
Domain: Configure privacy, content exclusions, and safeguards
Objective: 6.1
Select: 1
Q: Why is content exclusion not enough to protect a secret from every possible access?
A. It is removed automatically at the end of each working day
B. It is not a filesystem security boundary, and indirect access may not be detected
C. It works only while the developer's editor is connected to a debugger and the debugging session is running
D. It applies only to binary files and never to source code
Answer: B
Why: It is a guardrail for GitHub's tools. Use access controls and secret management for real protection.
Source: https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion, section "Limitations of content exclusion"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-056
Domain: Configure privacy, content exclusions, and safeguards
Objective: 6.1
Select: 1
Q: An organization owner wants to know who last changed the content exclusion settings. Where is that shown?
A. In the commit history of every excluded file
B. In the README of each repository affected by the change
C. On the content exclusion settings page, linking to the audit log
D. In the chat history of whoever saved the settings
Answer: C
Why: The settings page shows who and when. Exclusion settings are not commits, chats or README text.
Source: https://docs.github.com/en/copilot/how-tos/configure-content-exclusion/review-changes, section "Reviewing changes in your repository"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-057
Domain: Configure privacy, content exclusions, and safeguards
Objective: 6.2
Select: 1
Q: What can an administrator enable to stop Copilot returning suggestions that closely match public code on GitHub?
A. A branch protection rule on main
B. A code review policy for forks
C. A content exclusion on public repositories
D. A filter for matching public code
Answer: D
Why: The public code filter does this. Exclusion, branch protection and review policies control other things.
Source: https://learn.microsoft.com/en-us/training/modules/introduction-prompt-engineering-with-github-copilot/3-github-copilot-user-prompt-process-flow, section "5. Post-processing and response validation"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-058
Domain: Configure privacy, content exclusions, and safeguards
Objective: 6.2
Select: 1
Q: When will Copilot show references to matching public code?
A. When matching suggestions are allowed, or the product does not support Block mode
B. Only after the pull request containing the suggestion has been merged
C. When suggestions that match public code have been blocked in all products
D. Only when the repository that contains the matching code is private and has also been excluded from Copilot
Answer: A
Why: References appear when matches can be shown. Blocked matches are not offered, and the other conditions are unrelated.
Source: https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/copilot-for-common-tasks/find-matching-code, section "Introduction"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-059
Domain: Configure privacy, content exclusions, and safeguards
Objective: 6.2
Select: 1
Q: A developer on Copilot Business gets no inline suggestions in one particular file, but does in others. What should they check first?
A. Whether the model picker shows the newest model
B. Whether the repository has a LICENSE file
C. Whether the file has been committed at least once
D. Whether the file is affected by a content exclusion
Answer: D
Why: Per-file absence points to exclusion, which the status bar icon reports. The other items do not block a single file.
Source: https://docs.github.com/en/copilot/how-tos/troubleshoot-copilot/troubleshoot-common-issues, section "GitHub Copilot not working in some files"
Checked: 2026-12-26
Status: ai-checked

### GH300-S-060
Domain: Configure privacy, content exclusions, and safeguards
Objective: 6.1
Select: 1
Q: A repository administrator wants to use content exclusion. For which repositories can they configure it?
A. Every repository in the enterprise
B. Repositories they have only forked
C. Organization-owned repositories that they administer
D. Any public repository they have starred
Answer: C
Why: Their control covers the organisation repositories they administer, not starred, forked or all enterprise repositories.
Source: https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion, section "Who can configure content exclusion"
Checked: 2026-12-26
Status: ai-checked
