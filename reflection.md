# Reflection

Reflection

The biggest shift between the two GRASP briefs was in Resources and Proof, not Goal or Autonomy limits, which stayed close to how I had planned the project.

In the Cowork brief, MNGT 745-90 Assignment 4A was simply a connected folder with the vendor files and my rough notes. In the Code brief, Resources became a literal list of every input field, its data type, and the exact weights and gate from the finalized rubric. That level of precision was not needed for the work that I was asking it to do. Cowork was working with prose it needed to interpret and organize. Claude Code was building something that had to run correctly on specific inputs, so vague resources would have meant vague logic.

Proof changed even more. In the Cowork brief, Proof meant checking that extracted fields matched the source notes and that weights summed to 100 percent, something I could confirm by reading. In the Code brief, Proof meant actually running the tool against all three vendor profiles and a set of edge cases, because a scoring tool can look finished and still calculate something wrong, or let a bug slip past a single happy path test. A document I can read for accuracy and a tool I have to run for correctness need different standards of proof, and the second brief reflects that.

The clearest moment I overrode the agent was not a mistake Cowork made, it was a judgment call it correctly declined to make for me. When Cowork built the draft rubric, it folded SOC 2 Type II certification into a 5 percent weighted category rather than treating it as disqualifying, even though my own notes called it a minimum requirement. It flagged that gap directly instead of guessing, which was the right call. But left as a weighted category, a vendor missing that minimum could still score well overall. I overrode that by converting SOC 2 into a hard gate before locking the rubric, which is what correctly disqualified NorthGuard later despite otherwise strong numbers everywhere else.

I would trust this tool unsupervised for exactly what it does now, giving me a fast, consistent first read on vendor RFPs against criteria I have already defined and approved. I would not trust it to set the criteria itself, adjust its own weights, or make a final procurement decision without me reviewing the output first. A scoring error here would not cause outward harm on its own, but it could steer a real budget decision, which puts it in consequential but internal territory rather than something that should ever run fully autonomous.
