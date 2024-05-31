For many Discord bots, how commands are defined and executed is a lawless venture, characterized more by what the YouTube tutorial guy told them to do or the first version of the code that didn't immediately crash on them than by any consideration for best -- or at least standardized -- practice. With the functionalities Discord provides in its developer API and libraries evolving over its eight year lifespan, some bots support old-fashioned techniques like "read every message sent and check the ones that start with '!' for one of several following patterns with a big if-statement," some the more cultured [Slash Commands](https://support.discord.com/hc/en-us/articles/1500000368501-Slash-Commands-FAQ) finally introduced in the summer of 2022, some the newer umbrella of [Application Commands](https://discord.com/developers/docs/interactions/application-commands#application-commands) (of which Slash Commands are now considered a subcategory), and some yet a combination of these and other approaches. But the fundamental challenge remains the same: how do we advertise what our bot can do, accept inputs from users, conditionally deny certain inputs or users from certain features, execute those features in our backend, and get back to the user with the results of what they wanted to do? And, if our goal is to write good code -- as it should be -- how might we standardize our approach to developing commands, in all the myriad forms they may take, along the principles of SOLID code, object-oriented paradigms, decoupled logic, and so on?

This was the problem I (and everyone in this developer community) faced when developing Tournamention and, before that, [Condemned Souls](https://github.com/duckweedstudios/natebot). Stop me if you've heard this one before: once you had a bit of an idea of what you were doing, there were so many ways that all WORKED, to be sure; but not without the caveat of opening up a file you wrote a week ago and thinking, "What the hell was I doing? *such and such* would've been so much better!", ad infinitum -- and let's not even get started on working with others, where you get ego and blame involved. Perhaps to some extent us developers are never immune to this phenomenon, but with time on my hands, experience under my belt, and a keen notice that popular tech and entertainment players like [Midjourney](https://docs.midjourney.com/docs/midjourney-discord) and [Fortnite](https://www.fortnite.com/news/introducing-the-fortnite-leaderboard-in-discord) have been rolling out their own Discord bots, I sought a solution.

# The Architecture

Rendezvous's name comes from the letters "RDVS", standing for four of the components of a command's execution: "Replyer, Describer, Validator, Solver". Though this isn't wholly accurate in practice, it can be useful to think of this as the order of chainedfunction calls: `replyer -> describer -> validator -> solver`, with each step performing an important sole behavior before or after calling the next function in order to provide a useful result to the component before it. 

Let's examine a simplified version of the RendezvousCommand interface:

```typescript
interface RendezvousCommand<OutcomeType extends OutcomeTypeConstraint, SolverParams> {
    readonly interfacer: FrontendClassX | FrontendClassY | /* ... */;
    readonly replyer: (interaction: CommandInteraction, describedOutcome: DescribedOutcome) => Promise<Response>;
    readonly describer: (outcome: OutcomeType) => DescribedOutcome;
    readonly validator: (interaction: LimitedCommandInteraction) => Promise<SolverParams | OptionValidationErrorOutcome>;
    readonly solver: (solverParams: SolverParams) => Promise<OutcomeType>;

    readonly execute: (interaction: CommandInteraction) => Promise<void>;
}
```

From types and method signatures alone, you might be able to mostly infer what's going to happen when we make concrete `RendezvousCommand` subclasses and execute these steps in the appropriate order. The `RendezvousCommand` interface simply enforces that implementing subclasses have all the parts they need when they are made to support a particular frontend class.

With Discord bots, the most common Discord.js frontend class for our slash commands is the `SlashCommandBuilder`. As you probably know, Discord.js gives us this [Builder-pattern](https://refactoring.guru/design-patterns/builder) class to choose the name, description, and input options for our slash commands. To deploy our commands, Discord takes *inhale* a PUT request with an Array<