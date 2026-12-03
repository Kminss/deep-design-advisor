# AI features checklist (adding LLMs or generative AI to a product)

Legend: [high] / [medium] / [low] = how hard it is to change later.

## Problem definition
- [high] Is AI really needed? Would rules, search, or templates solve 80% of it? (XY problem check.)
- [high] How will you judge that it "works well"? Did you build an evaluation set first (dozens of real inputs with expected results)? Without one, you cannot tell whether a prompt or model change made things better.
- [medium] How bad is a wrong answer (a suggestion / customer-facing guidance / a decision about money or policy)? The worse it is, the more you need human review or visible sources.

## Cost and performance
- [high] Have you estimated monthly cost as cost per request × expected calls? Is there a per-user limit against abuse?
- [medium] Does latency fit the screen flow? If slow, do you need streaming, async processing, or caching?
- [medium] What happens on provider outages or rate limits (failure message, default, fallback model)?

## Data and security
- [high] Are you sending personal or internal data to an external model? Have you checked the provider's retention and training policy, and whether outsourcing or cross-border transfer notices are needed? (See data-privacy.md.)
- [medium] If user input or external documents go into the prompt, what is the blast radius when instructions inside them make the model misbehave (prompt injection)? Are the actions (tools) the model can take limited?
- [medium] Do you log inputs and outputs? If so, how are personal data masked and how long are logs kept?

## Operations
- [medium] Are prompts versioned with the code and compared against the evaluation set when changed?
- [medium] If the model you use is retired, what does switching cost? Do you depend on features only one model has?
- [low] Is there a path to collect user feedback (thumbs up, reports) back into the evaluation set?
