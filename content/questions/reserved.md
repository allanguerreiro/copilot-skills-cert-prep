# GH-300 reserved bank

60 original questions. Status `ai-checked`: written by AI from the cited page, not yet reviewed by a person.

### GH300-R-001
Domain: Use GitHub Copilot responsibly
Objective: 1.1
Select: 1
Q: A team wants users to understand why its AI feature behaves as it does, with clear statements of what it can and cannot do. Which principle guides this?
A. Inclusiveness
B. Accountability
C. Fairness
D. Transparency
Answer: D
Why: Transparency is about explaining systems and being honest about limits. The other principles address equal treatment, reach and responsibility.
Source: https://learn.microsoft.com/en-us/training/modules/responsible-ai-with-github-copilot/3-six-principles-of-responsible-ai, section "Microsoft and GitHub's six principles of responsible AI"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-002
Domain: Use GitHub Copilot responsibly
Objective: 1.1
Select: 1
Q: Personal data is pseudonymised and only the data the feature needs is collected. Which principle do these practices serve?
A. Reliability and safety
B. Privacy and security
C. Inclusiveness
D. Transparency
Answer: B
Why: Minimisation and pseudonymisation protect personal data. They are not about consistent behaviour, explanation or accessibility.
Source: https://learn.microsoft.com/en-us/training/modules/responsible-ai-with-github-copilot/3-six-principles-of-responsible-ai, section "Microsoft and GitHub's six principles of responsible AI"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-003
Domain: Use GitHub Copilot responsibly
Objective: 1.1
Select: 1
Q: A feature must resist harmful manipulation and behave safely under unexpected conditions. Which principle covers this?
A. Privacy and security
B. Fairness
C. Reliability and safety
D. Accountability
Answer: C
Why: Robust, safe behaviour is reliability and safety. The others concern responsibility, equal treatment and data protection.
Source: https://learn.microsoft.com/en-us/training/modules/responsible-ai-with-github-copilot/3-six-principles-of-responsible-ai, section "Reliability and safety: AI systems should perform reliably and safely"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-004
Domain: Use GitHub Copilot responsibly
Objective: 1.1
Select: 2
Q: Which TWO are documented risks of Copilot code review? (Choose two.)
A. It may report problems that do not exist in the code
B. It blocks every pull request written by a new contributor
C. It can only review code that has already been merged
D. It deletes the branch when it finds a serious problem
E. It may miss problems, especially in large or complex changes
Answer: A, E
Why: Misses and false positives are both documented. It does not delete branches, wait for merges or block newcomers.
Source: https://docs.github.com/en/copilot/responsible-use/agents, section "7. Limitations"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-005
Domain: Use GitHub Copilot responsibly
Objective: 1.1
Select: 1
Q: Why should code from inline suggestions be reviewed carefully in security-sensitive applications?
A. Generated code can expose sensitive information or contain vulnerabilities
B. Suggestions stop working as soon as a project handles personal data
C. Suggestions are always copied unchanged from a single public project
D. The editor executes each suggestion in the background before it decides to show it to the developer
Answer: A
Why: The risk is insecure output. Suggestions are generated, keep working on such projects and are not executed to be shown.
Source: https://docs.github.com/en/copilot/responsible-use/inline-suggestions, section "7. Limitations"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-006
Domain: Use GitHub Copilot responsibly
Objective: 1.1
Select: 1
Q: An organisation plans to let an AI agent take actions that are hard to reverse in a financial system. What does GitHub's guidance call for?
A. No review, because agents are more consistent than people
B. Letting the agent approve its own actions to avoid delay
C. Extra caution, with human oversight and further precautions
D. Using the agent only outside of normal working hours
Answer: C
Why: Irreversible, consequential actions need more care. Consistency, timing or self-approval are not safeguards.
Source: https://docs.github.com/en/copilot/responsible-use/agents, section "10. Best practices for deploying and adopting GitHub Copilot"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-007
Domain: Use GitHub Copilot responsibly
Objective: 1.2
Select: 1
Q: When reviewing a suggestion, which qualities does GitHub advise considering besides functionality and security?
A. Line count and file size only
B. Readability and maintainability
C. How quickly it was generated
D. Whether it uses the newest syntax
Answer: B
Why: Code must be kept up later. Size, generation speed and novelty do not measure that.
Source: https://docs.github.com/en/copilot/get-started/best-practices, section "Check Copilot's work"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-008
Domain: Use GitHub Copilot responsibly
Objective: 1.2
Select: 1
Q: How should AI-generated code be validated?
A. By checking that it has the same number of lines as similar code
B. By asking the same model whether it is confident in the answer
C. Only when the change is going to be made directly on the branch that is deployed to production
D. Like a colleague's work: assess, test and confirm before relying on it
Answer: D
Why: Independent review and testing apply everywhere. A model's confidence or line counts prove nothing.
Source: https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-engineering, section "Review Copilot's output"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-009
Domain: Use GitHub Copilot responsibly
Objective: 1.2
Select: 1
Q: Which request is Copilot NOT designed for?
A. Answering questions unrelated to coding and technology
B. Generating regular expressions
C. Explaining and commenting existing code
D. Writing tests and other repetitive code
Answer: A
Why: It is a coding assistant. The other tasks are listed among its strengths.
Source: https://docs.github.com/en/copilot/get-started/best-practices, section "Understand Copilot's strengths and weaknesses"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-010
Domain: Use GitHub Copilot responsibly
Objective: 1.2
Select: 1
Q: A pull request summary was generated, and more commits were pushed afterwards. What is true?
A. The old summary is deleted and reviewers see an empty description
B. The summary updates itself silently every time that a new commit is pushed to the pull request branch
C. The pull request is closed until a new summary has been produced
D. The summary is not refreshed automatically and must be requested again and reviewed
Answer: D
Why: Summaries are static until requested again. Nothing is updated, closed or deleted automatically.
Source: https://docs.github.com/en/copilot/responsible-use/chat, section "7. Limitations"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-011
Domain: Use GitHub Copilot responsibly
Objective: 1.2
Select: 1
Q: What may Copilot cloud agent do even when the policy for suggestions matching public code is set to block?
A. Send the matching code to its original author and wait for written approval before doing anything else
B. Merge the matching code directly into the default branch without review
C. Generate code matching public code, showing the matches in the session logs
D. Disable the policy for the rest of the organization until the task ends
Answer: C
Why: The agent can still produce matches and reports them. It does not merge on its own, change policy or contact authors.
Source: https://docs.github.com/en/copilot/responsible-use/agents, section "7. Limitations"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-012
Domain: Use GitHub Copilot features
Objective: 2.1
Select: 1
Q: What does the prompt "/tests Generate unit tests for this function. Validate both success and failure, and include edge cases." combine?
A. A content exclusion rule with a pattern for the test files
B. A slash command for the task with specific requirements for the output
C. A shell command with a pipe into the project's test runner
D. A custom instruction that is saved in the repository and applies to every later conversation
Answer: B
Why: The command states the task and the text refines it. It is not a shell command, a standing instruction or an exclusion.
Source: https://docs.github.com/en/copilot/tutorials/copilot-cookbook/testing-code/generate-unit-tests, section "Example prompt"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-013
Domain: Use GitHub Copilot features
Objective: 2.1
Select: 2
Q: In Copilot Chat in VS Code, which TWO are slash commands? (Choose two.)
A. /explain
B. #sym
C. /fix
D. #selection
E. #file
Answer: A, C
Why: /explain and /fix are commands. The items that start with # are chat variables.
Source: https://docs.github.com/en/copilot/reference/chat-cheat-sheet, section "Slash commands"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-014
Domain: Use GitHub Copilot features
Objective: 2.1
Select: 1
Q: How can a developer get an inline suggestion by describing intent in the source file?
A. Write a natural language comment describing what the code should do
B. Add the description to the repository's LICENSE file
C. Commit an empty file with the right name and wait for Copilot to open a pull request that fills it
D. Rename the file to the name of the function that is wanted
Answer: A
Why: Comments prompt suggestions. The other actions do not request code.
Source: https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/copilot-for-common-tasks/get-ide-code-suggestions, section "Getting code suggestions"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-015
Domain: Use GitHub Copilot features
Objective: 2.2
Select: 1
Q: How do you run a shell command inside an interactive Copilot CLI session without calling the model?
A. Prefix it with #
B. Prefix it with /plan
C. Prefix it with !
D. Prefix it with @
Answer: C
Why: ! runs the command directly. @ attaches files and /plan shapes a plan using the model.
Source: https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/overview, section "Run shell commands"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-016
Domain: Use GitHub Copilot features
Objective: 2.2
Select: 1
Q: When you start Copilot CLI in a folder, why does it ask you to confirm that you trust it?
A. It may attempt to read, modify and execute files in and below that folder
B. It can only start in folders that already contain a README file
C. It uploads the whole folder to a public gist before the first prompt
D. It needs permission to change the Git user name and email address that are used in commits of the session
Answer: A
Why: Trust matters because the agent acts on those files. It does not publish the folder, change identity or require a README.
Source: https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/overview, section "Using Copilot CLI"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-017
Domain: Use GitHub Copilot features
Objective: 2.2
Select: 1
Q: Which permission must a fine-grained personal access token have to authenticate Copilot CLI?
A. Actions secrets
B. Repository administration
C. Billing management
D. Copilot Requests
Answer: D
Why: That permission is the one required. The others grant unrelated, broader powers.
Source: https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli, section "Authenticating with a personal access token"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-018
Domain: Use GitHub Copilot features
Objective: 2.2
Select: 1
Q: What does GitHub advise about permissions when running Copilot CLI in automation?
A. Always pass --allow-all so that the job never stops
B. Grant only the tools and access needed for the task
C. Give the job an owner's token to avoid permission errors
D. Grant nothing and answer each prompt during the run
Answer: B
Why: Least privilege. Broad options belong in sandboxes, and unattended runs cannot answer prompts.
Source: https://docs.github.com/en/copilot/how-tos/copilot-cli/automate-copilot-cli/run-cli-programmatically, section "Tips for using Copilot CLI programmatically"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-019
Domain: Use GitHub Copilot features
Objective: 2.3
Select: 1
Q: For which request is using /fleet with several subagents LEAST likely to help?
A. Running separate test suites for unrelated packages
B. Refactoring many files that do not depend on each other
C. A task whose steps must be done strictly one after another
D. Updating several independent modules of a project
Answer: C
Why: Parallel agents help with independent work. Sequential work cannot be spread out.
Source: https://docs.github.com/en/copilot/concepts/agent-capabilities/choosing-and-delegating-agent-work/delegating-and-parallelizing-work-with-agents, section "Considerations when using the /fleet command"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-020
Domain: Use GitHub Copilot features
Objective: 2.3
Select: 1
Q: What is a cost consideration when splitting work among subagents?
A. Each interacts with a model on its own, so more AI credits may be consumed
B. Each subagent requires a separate Copilot subscription
C. Subagents double the price of the repository's Actions runners
D. Subagents are free of charge, because only the requests made by the main agent are ever counted and billed
Answer: A
Why: More model interactions can mean more credits. No extra subscriptions or runner pricing changes are involved.
Source: https://docs.github.com/en/copilot/concepts/agent-capabilities/choosing-and-delegating-agent-work/delegating-and-parallelizing-work-with-agents, section "Considerations when using the /fleet command"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-021
Domain: Use GitHub Copilot features
Objective: 2.3
Select: 1
Q: Which statement about the policy "MCP servers in Copilot" is correct?
A. It can only be changed by each developer in the editor settings
B. It is enabled by default and governs every Copilot Free user worldwide
C. It controls which programming languages may be used to write the MCP servers that developers of any plan connect
D. It is disabled by default and governs Business and Enterprise users of those who configure it
Answer: D
Why: It is an organisation or enterprise policy. It does not govern individual plans or implementation languages.
Source: https://docs.github.com/en/copilot/concepts/customizations/mcp, section "Overview of Model Context Protocol (MCP)"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-022
Domain: Use GitHub Copilot features
Objective: 2.3
Select: 1
Q: Which command asks Copilot to review local changes before you commit them?
A. /commit
B. /review
C. /compact
D. /clear
Answer: B
Why: /review starts a local review. The others do not review code.
Source: https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review, section "Local code review"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-023
Domain: Use GitHub Copilot features
Objective: 2.3
Select: 2
Q: Which TWO are types of custom instructions GitHub documents? (Choose two.)
A. Personal instructions
B. Compiler instructions
C. Runner instructions
D. Billing instructions
E. Organization custom instructions
Answer: A, E
Why: Instructions exist at personal, repository and organisation levels. The other names are not instruction types.
Source: https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions, section "Types of custom instructions"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-024
Domain: Use GitHub Copilot features
Objective: 2.3
Select: 1
Q: In Copilot Chat on GitHub.com, which instructions have the highest precedence when they conflict?
A. Agent instructions
B. Personal instructions
C. Organization instructions
D. Repository-wide instructions
Answer: B
Why: On that surface personal comes first, then repository, then organisation. Other clients define no general order.
Source: https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions, section "Precedence of custom instructions"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-025
Domain: Use GitHub Copilot features
Objective: 2.4
Select: 1
Q: An enterprise owner has set a policy to disabled everywhere. What can an organization owner do?
A. Turn it on temporarily for the organization, for a period of no more than thirty days at a time
B. Enable it for the organization, since the lower level always wins
C. Nothing at organization level, because that choice cannot be overridden
D. Enable it for individual users who ask for it by email
Answer: C
Why: Explicit enterprise choices bind organisations. There is no per-request or temporary override.
Source: https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/manage-policies, section "Managing policies and features for GitHub Copilot in your organization"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-026
Domain: Use GitHub Copilot features
Objective: 2.4
Select: 1
Q: A user receives Copilot from two organizations of one enterprise that configured a policy differently. What usually applies?
A. The least restrictive configuration, with some exceptions
B. The configuration of the organization created most recently
C. The most restrictive configuration, without exception
D. No policy at all until the organizations agree
Answer: A
Why: Within one enterprise the least restrictive usually wins. Age of the organisation is irrelevant.
Source: https://docs.github.com/en/copilot/concepts/enterprise/policies, section "What about users with multiple licenses?"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-027
Domain: Use GitHub Copilot features
Objective: 2.4
Select: 1
Q: How can members without a Copilot license use Copilot code review on GitHub.com?
A. A member borrows the access token of a licensed colleague and uses it to request the review of the pull request
B. Each member pays for single reviews from a personal card on the pull request
C. It is on by default for everyone with read access to any public repository
D. An administrator or owner enables it, and its AI credits are billed to the organization
Answer: D
Why: It is an opt-in billed to the organisation. Personal payment, default access and token sharing are not how it works.
Source: https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/enable-copilot-code-review, section "Enabling GitHub Copilot code review in your organization"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-028
Domain: Use GitHub Copilot features
Objective: 2.4
Select: 1
Q: An administrator wants to list every Copilot seat an organization is billed for, using the REST API. Which endpoint fits?
A. POST /orgs/{org}/copilot/billing/selected_users
B. GET /repos/{owner}/{repo}/copilot/suggestions
C. GET /orgs/{org}/copilot/billing/seats
D. DELETE /orgs/{org}/copilot/billing/selected_teams
Answer: C
Why: The GET seats endpoint lists assignments. POST buys seats, DELETE cancels them and the last is not the listing endpoint.
Source: https://docs.github.com/en/rest/copilot/copilot-user-management, section "List all Copilot seat assignments for an organization"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-029
Domain: Understand GitHub Copilot data and architecture
Objective: 3.1
Select: 1
Q: What happens to personal data found in the content sent for code generation, according to the flow Microsoft describes?
A. It is stored in the repository as a comment next to the suggestion
B. Content filtering works to remove it before the model generates code
C. It is forwarded to the organization owner for manual approval
D. It is added to the suggestion so that the code is more personalised
Answer: B
Why: Filtering protects personal data. It is not reused, committed or sent for approval.
Source: https://learn.microsoft.com/en-us/training/modules/introduction-prompt-engineering-with-github-copilot/3-github-copilot-user-prompt-process-flow, section "3. Toxicity filtering"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-030
Domain: Understand GitHub Copilot data and architecture
Objective: 3.1
Select: 1
Q: Over which protocol is the user's prompt transmitted to GitHub Copilot's servers?
A. HTTPS
B. SMTP
C. Telnet
D. FTP
Answer: A
Why: The transmission is encrypted over HTTPS. The other protocols are not used for this.
Source: https://learn.microsoft.com/en-us/training/modules/introduction-prompt-engineering-with-github-copilot/3-github-copilot-user-prompt-process-flow, section "1. Secure prompt transmission and context gathering"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-031
Domain: Understand GitHub Copilot data and architecture
Objective: 3.1
Select: 1
Q: What does a client send to GitHub so that the correct content exclusion policy can be returned?
A. A screenshot of the editor
B. The full text of each file
C. The developer's commit history
D. The current repository URL
Answer: D
Why: Only the URL is needed to find the policy. File contents and history are not sent for this.
Source: https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion, section "Data sent to GitHub"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-032
Domain: Understand GitHub Copilot data and architecture
Objective: 3.2
Select: 1
Q: What is a practical way to work within a model's context window on a complex problem?
A. Ask the same broad question in many parallel windows
B. Paste every file of the whole project into a single message and ask for all of the changes at once
C. Remove all code and describe the project in one word
D. Break it into smaller, focused queries with the relevant snippets
Answer: D
Why: Focused queries fit the window. Flooding it, repeating or removing all detail does not help.
Source: https://learn.microsoft.com/en-us/training/modules/introduction-prompt-engineering-with-github-copilot/4-github-copilot-data, section "Limited context windows"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-033
Domain: Understand GitHub Copilot data and architecture
Objective: 3.2
Select: 1
Q: When does Copilot CLI automatically start compacting the conversation in the background?
A. When the context is completely full
B. When the context reaches roughly 80% of its capacity
C. After exactly twenty messages
D. Only when the user enters the compaction command by hand, never on its own initiative
Answer: B
Why: Background compaction starts near 80% to leave a buffer. It does not wait for a full window, a message count or a command.
Source: https://docs.github.com/en/copilot/concepts/prompting-and-context/context-management, section "When compaction happens"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-034
Domain: Understand GitHub Copilot data and architecture
Objective: 3.2
Select: 1
Q: Which statement about context window sizes is correct?
A. All models share one fixed size that never changes
B. The size depends only on the editor theme and layout
C. Each model has its own, and the sizes change as models change
D. The size is set by the number of files and the total number of lines that the repository contains
Answer: C
Why: It is a property of the model, not of the repository or the editor.
Source: https://learn.microsoft.com/en-us/training/modules/introduction-prompt-engineering-with-github-copilot/4-github-copilot-data, section "Limited context windows"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-035
Domain: Understand GitHub Copilot data and architecture
Objective: 3.2
Select: 1
Q: Why might pull request text completion be less accurate on a very large pull request?
A. Some of its content may not fit into the request sent to the model
B. Large pull requests are always rejected by the public code filter
C. The model reads only the title once there are more than ten files
D. Completion switches to a language other than the one in use
Answer: A
Why: Size limits cut context. The filter, a title-only rule and language switching are not the cause.
Source: https://docs.github.com/en/copilot/responsible-use/inline-suggestions, section "7. Limitations"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-036
Domain: Understand GitHub Copilot data and architecture
Objective: 3.2
Select: 1
Q: A generated pull request description states something plausible that is false. Which limitation is this?
A. A rate limit on Copilot requests
B. Content exclusion of the changed files
C. A mismatch in branch protection rules
D. Hallucination by the language model
Answer: D
Why: Plausible but false text is hallucination. The other items do not invent facts.
Source: https://docs.github.com/en/copilot/responsible-use/inline-suggestions, section "7. Limitations"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-037
Domain: Apply prompt engineering and context crafting
Objective: 4.1
Select: 1
Q: A developer asks for a temperature conversion function with only a comment and no examples. Which approach is this?
A. Fine-tuned
B. Zero-shot
C. Few-shot
D. One-shot
Answer: B
Why: No examples means zero-shot. One-shot and few-shot supply examples, and no model was fine-tuned.
Source: https://learn.microsoft.com/en-us/training/modules/introduction-prompt-engineering-with-github-copilot/2-prompt-engineering-foundations-best-practices, section "Zero-shot learning"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-038
Domain: Apply prompt engineering and context crafting
Objective: 4.1
Select: 1
Q: What does the "Surround" principle suggest?
A. Wrap every prompt in quotation marks and brackets
B. Repeat the request before and after the code block
C. Use descriptive filenames and keep related files open
D. Add as many unrelated files as the window allows
Answer: C
Why: Surround is about relevant context. Punctuation, repetition and unrelated files are not.
Source: https://learn.microsoft.com/en-us/training/modules/introduction-prompt-engineering-with-github-copilot/2-prompt-engineering-foundations-best-practices, section "Principles of prompt engineering"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-039
Domain: Apply prompt engineering and context crafting
Objective: 4.1
Select: 2
Q: Which TWO practices does GitHub recommend when writing prompts? (Choose two.)
A. Keep the conversation history relevant to the current task
B. Give examples of inputs and expected outputs
C. Use vague words so that Copilot can be more creative
D. Put every requirement in a separate, unrelated conversation
E. Avoid naming the libraries that you want to use
Answer: A, B
Why: Examples and relevant history help. Scattering requirements, vagueness and hiding library choices hurt.
Source: https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-engineering, section "Give examples"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-040
Domain: Apply prompt engineering and context crafting
Objective: 4.1
Select: 1
Q: You want Copilot to use a specific library in its completions. What helps?
A. Add the import at the top of the file or name the library
B. Ask for the code without saying which language is used
C. Delete the existing imports so that Copilot can choose
D. Rename the repository after the library's author
Answer: A
Why: Imports and naming the library make the intent explicit. The other actions remove information.
Source: https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-engineering, section "Avoid ambiguity"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-041
Domain: Apply prompt engineering and context crafting
Objective: 4.2
Select: 1
Q: Which step comes right after the prompt and context pass the proxy and content filtering?
A. The developer's feedback is collected
B. The suggestion is delivered to the user
C. The language model generates a suggestion
D. The public code match check is applied
Answer: C
Why: Generation follows inbound filtering. Matching checks, delivery and feedback come after generation.
Source: https://learn.microsoft.com/en-us/training/modules/introduction-prompt-engineering-with-github-copilot/3-github-copilot-user-prompt-process-flow, section "4. Code generation with LLM"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-042
Domain: Apply prompt engineering and context crafting
Objective: 4.2
Select: 1
Q: Besides the prompt, what does Copilot use in a chat to generate a response?
A. The contents of every website the developer has visited
B. Only the exact words typed in the latest message
C. Emails from the account used to sign in
D. Context such as the current file and the conversation history
Answer: D
Why: Current code and history are context. Browsing history and email are not.
Source: https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-engineering, section "Prompt engineering for GitHub Copilot"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-043
Domain: Apply prompt engineering and context crafting
Objective: 4.2
Select: 1
Q: An earlier turn sent the conversation in a wrong direction. What can you do in Copilot CLI?
A. Rewind to an earlier prompt with /undo or /rewind
B. Lower the number of files in the project
C. Ask an administrator to reset your seat
D. Exclude the repository from Copilot altogether
Answer: A
Why: Rewinding removes irrelevant turns. The other actions do not edit the conversation.
Source: https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-engineering, section "Keep history relevant"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-044
Domain: Apply prompt engineering and context crafting
Objective: 4.2
Select: 1
Q: What is a way to manage a long multi-step conversation efficiently?
A. Paste the whole earlier implementation in every turn
B. Summarise what was agreed when asking for the next step
C. Ask for all five steps again after each answer
D. Avoid mentioning earlier work even when it matters
Answer: B
Why: A short summary keeps what matters. Repeating everything costs more and omitting it loses needed context.
Source: https://learn.microsoft.com/en-us/training/modules/introduction-prompt-engineering-with-github-copilot/2-prompt-engineering-foundations-best-practices, section "Chain prompting and managing chat history"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-045
Domain: Improve developer productivity with GitHub Copilot
Objective: 5.1
Select: 1
Q: Why might a team use Copilot to move old Perl scripts to a more common language?
A. To guarantee that the new scripts will contain no vulnerabilities
B. To stop Copilot from suggesting code for those scripts
C. To remove the need for anyone to read or test the scripts again once Copilot has translated them
D. To make the code easier to maintain for more people in the organization
Answer: D
Why: Wider familiarity helps maintenance. Translation removes neither testing nor security review.
Source: https://docs.github.com/en/copilot/tutorials/copilot-cookbook/refactor-code/translate-code, section "Translating code to a different programming language"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-046
Domain: Improve developer productivity with GitHub Copilot
Objective: 5.1
Select: 2
Q: Which TWO tasks are listed among the things Copilot does best? (Choose two.)
A. Explaining and commenting code
B. Writing tests and repetitive code
C. Approving releases for production
D. Replacing the developer's own judgment
E. Answering questions about any topic at all
Answer: A, B
Why: Tests, repetition and explanation are strengths. Judgment, unrelated topics and release approval stay with people.
Source: https://docs.github.com/en/copilot/get-started/best-practices, section "Understand Copilot's strengths and weaknesses"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-047
Domain: Improve developer productivity with GitHub Copilot
Objective: 5.1
Select: 1
Q: Copilot's explanations of a codebase are poor, and the code uses names such as x1 and tmp2 throughout. What is a sensible step?
A. Use descriptive names and structure the code into small components
B. Make the existing names even shorter to save tokens
C. Remove the unit tests and the comments so that there is much less text for Copilot to read
D. Merge all files into one so that nothing is split
Answer: A
Why: Readable code gives better context. Shorter names, removing tests or one huge file make it worse.
Source: https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-engineering, section "Follow good coding practices"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-048
Domain: Improve developer productivity with GitHub Copilot
Objective: 5.1
Select: 1
Q: What does the rewrite tutorial's plan say about redesign while translating legacy code?
A. Fix all unrelated defects in the same pull request
B. Change the algorithms whenever the new language allows it
C. Translate first and redesign later, keeping behaviour the same
D. Redesign every API while translating so that both happen once
Answer: C
Why: Keeping behaviour makes each piece verifiable. Mixing redesign or unrelated fixes hides regressions.
Source: https://docs.github.com/en/copilot/tutorials/automate-workflows/modernize-legacy-code, section "Rules"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-049
Domain: Improve developer productivity with GitHub Copilot
Objective: 5.2
Select: 1
Q: After Copilot generates a test suite, what should you do about coverage?
A. Delete the tests that fail until all of them pass
B. Review the tests and add cases that are missing
C. Keep only the tests with the shortest names
D. Assume every scenario is covered by the slash command
Answer: B
Why: Generated tests may not cover everything. Removing failures or filtering by name hides problems.
Source: https://docs.github.com/en/copilot/tutorials/write-tests, section "Slash command"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-050
Domain: Improve developer productivity with GitHub Copilot
Objective: 5.2
Select: 1
Q: How does the tutorial suggest getting more accurate integration tests?
A. Ask for every test of the system in one sentence
B. Request the tests before any code exists to be called
C. Break the request into smaller, manageable pieces
D. Omit the name of the function being tested
Answer: C
Why: Smaller requests give better tests. Vague or premature requests give the model less to work with.
Source: https://docs.github.com/en/copilot/tutorials/write-tests, section "Example class: BankAccount with notification services"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-051
Domain: Improve developer productivity with GitHub Copilot
Objective: 5.2
Select: 1
Q: Which practice does GitHub list to reduce the risk of SQL injection?
A. Hard-coded credentials
B. Larger database timeouts
C. Longer variable names
D. Parameterized queries
Answer: D
Why: Parameters keep data apart from the query. Names and timeouts do not, and hard-coded secrets add risk.
Source: https://docs.github.com/en/copilot/tutorials/copilot-cookbook/analyze-security/find-vulnerabilities, section "Finding existing vulnerabilities in code"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-052
Domain: Improve developer productivity with GitHub Copilot
Objective: 5.2
Select: 1
Q: A function rejects prices of zero or less and above 1000. Which test value checks the upper boundary that must be ACCEPTED?
A. 0
B. 1000
C. 1500
D. -10
Answer: B
Why: 1000 is the largest valid price. 0 and -10 test the lower rule and 1500 is rejected.
Source: https://docs.github.com/en/copilot/tutorials/copilot-cookbook/testing-code/generate-unit-tests, section "Example scenario"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-053
Domain: Configure privacy, content exclusions, and safeguards
Objective: 6.1
Select: 1
Q: An organization owner sets content exclusions. Whom do they affect?
A. Users assigned a Copilot seat through that organization
B. Every person on GitHub who can view the repositories
C. Only the owner who saved the exclusion settings
D. All users of the same IDE, in any organization
Answer: A
Why: Organisation rules follow its seats. They are not global, personal to the owner or tied to an IDE.
Source: https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion, section "Who can configure content exclusion"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-054
Domain: Configure privacy, content exclusions, and safeguards
Objective: 6.1
Select: 1
Q: How does the scope of enterprise exclusion rules differ from organization rules?
A. Enterprise rules stop applying as soon as one of the organizations adds exclusion rules of its own
B. Enterprise rules apply only to repository administrators
C. Enterprise rules apply to all Copilot users in the enterprise
D. Enterprise rules cover only files that are not under Git
Answer: C
Why: The enterprise level reaches everyone in it. It is not limited to administrators, replaced by organisation rules or to non-Git files.
Source: https://docs.github.com/en/copilot/how-tos/configure-content-exclusion/exclude-content-from-copilot, section "Configuring content exclusion for your enterprise"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-055
Domain: Configure privacy, content exclusions, and safeguards
Objective: 6.1
Select: 2
Q: Which TWO statements about limits of content exclusion are correct? (Choose two.)
A. It does not apply to symbolic links
B. It revokes repository permissions for excluded paths
C. It stops every third-party MCP server from reading the files
D. It only works for files smaller than one kilobyte
E. Indirect information from the IDE, such as type hints, may still be used
Answer: A, E
Why: Symlinks and indirect semantic data are documented gaps. Third-party servers are not guaranteed to comply and permissions are unchanged.
Source: https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion, section "Limitations of content exclusion"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-056
Domain: Configure privacy, content exclusions, and safeguards
Objective: 6.1
Select: 1
Q: Which notation is used to specify excluded file paths?
A. Full web addresses of each individual file
B. fnmatch patterns, matched without regard to case
C. Regular expressions, matched with exact case only
D. SQL LIKE expressions with percent signs
Answer: B
Why: Paths use case-insensitive fnmatch patterns. The other notations are not used.
Source: https://docs.github.com/en/copilot/how-tos/configure-content-exclusion/exclude-content-from-copilot, section "Configuring content exclusion for your repository"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-057
Domain: Configure privacy, content exclusions, and safeguards
Objective: 6.2
Select: 1
Q: The extension reports it could not connect and activation failed. Which action does GitHub suggest for requesting a new token?
A. Delete the repository and clone it once more
B. Rename the file that was open at the time
C. Add a content exclusion for the current folder
D. Sign out of Copilot in the IDE and sign in again
Answer: D
Why: Signing in again requests a new token. The other actions do not affect authentication.
Source: https://docs.github.com/en/copilot/how-tos/troubleshoot-copilot/troubleshoot-common-issues, section "Error: "GitHub Copilot could not connect to server. Extension activation failed""
Checked: 2026-12-26
Status: ai-checked

### GH300-R-058
Domain: Configure privacy, content exclusions, and safeguards
Objective: 6.2
Select: 1
Q: Copilot stops working for the whole team at once. What is a sensible first check?
A. GitHub's status page for active incidents
B. The license file of the main repository
C. The number of stars on the repository
D. Each developer's preferred indentation size
Answer: A
Why: A simultaneous failure suggests a service incident. The other items cannot cause it.
Source: https://docs.github.com/en/copilot/how-tos/troubleshoot-copilot/troubleshoot-common-issues, section "Troubleshooting common issues with GitHub Copilot"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-059
Domain: Configure privacy, content exclusions, and safeguards
Objective: 6.2
Select: 1
Q: A developer receives limited or no suggestions while writing very common code. Which setting might explain it?
A. Line numbers have been turned off
B. The repository is configured to indent its source files with tabs instead of spaces
C. The editor's font size has been increased
D. Duplication detection against public code is enabled
Answer: D
Why: Filtering public-code matches can suppress common snippets. Display and formatting settings do not.
Source: https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/copilot-for-common-tasks/get-ide-code-suggestions, section "Getting code suggestions"
Checked: 2026-12-26
Status: ai-checked

### GH300-R-060
Domain: Configure privacy, content exclusions, and safeguards
Objective: 6.2
Select: 1
Q: Roughly above what suggestion length does the public code matching filter described by Microsoft apply?
A. About 150 characters
B. About 15,000 characters
C. About 1,500 characters
D. About 15 characters
Answer: A
Why: The filter looks at matches of about 150 characters. The other lengths are not the documented threshold.
Source: https://learn.microsoft.com/en-us/training/modules/introduction-prompt-engineering-with-github-copilot/3-github-copilot-user-prompt-process-flow, section "5. Post-processing and response validation"
Checked: 2026-12-26
Status: ai-checked
