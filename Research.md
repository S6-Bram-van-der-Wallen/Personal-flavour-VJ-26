# Design Challenge
I will design a Web application to enable developers in software development to analyze the greenness of their AI integration in their software project with their GitHub repo to make their AI usage more green.
One thing to mention is that I want to minimize the AI usage within this tool. I want the basics to work without AI and only needing AI to increase the potenty of the application to use less resources.
# Sub questions
## How can a web application read code from a GitHub repository?
## How can AI usage be recognized within a software project?
**Research Pattern:** Realise as an expert.
**Available product analysis.** Are there existing tools for recognizing AI usage within software?
    Static code analysis tools are used to analysing code and used patterns. These don't normally check on greenness, so creating a custom static analysis tool or altering an existing tool might be the best option. Asking Google for existing code analysis which only check for AI usage design patterns didn't give a proper result. That's why I turned to Mistral.ai for advice. In this chat you can see I asked if there are existing static code analysis tools which check design patterns of AI: https://chat.mistral.ai/chat/f04f3bd8-8e4d-43f7-9da7-4a895fa2b504. The only interesting results where Semgrep. Semgrep allows custom rule creation for pattern-based detection. So after this I started searching for code analysis tools which allow for custom rule creation. The products I've found are:
    - Datadog (only 14 day free trial)
    - Semgrep (free but limited functionality)
## What types of AI usages are commonly used?
## What AI design patterns are considered green?
## What existing tools exist for analyzing GitHub repositories and making reports?
