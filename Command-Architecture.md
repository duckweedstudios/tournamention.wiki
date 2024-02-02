For many Discord bots, how commands are defined and executed is a lawless venture, characterized more by what the YouTube tutorial guy told them to do or the first version of the code that didn't immediately crash on them than by any consideration for best -- or at least standardized -- practice. With the functionalities Discord provides in its developer API and libraries evolving over its eight year lifespan, some bots support old-fashioned techniques like "read every message sent and check the ones that start with '!' for one of several following patterns with a big if-statement," some the more cultured [Slash Commands](https://support.discord.com/hc/en-us/articles/1500000368501-Slash-Commands-FAQ) finally introduced in the summer of 2022, some the newer umbrella of [Application Commands](https://discord.com/developers/docs/interactions/application-commands#application-commands) (of which Slash Commands are now considered a subcategory), and some yet a combination of these and other approaches. But the fundamental challenge remains the same: how do we advertise what our bot can do, accept inputs from users, conditionally deny certain inputs or users from certain features, execute those features in our trendy backend, and get back to the user with the results of what they wanted to do? And, if our goal is to write good code -- as it should be -- how might we standardize our approach to developing commands, in all the myriad forms they may take, along the principles of SOLID code, object-oriented paradigms, decoupled logic, and so on?

This was the problem I (and everyone in this developer community) faced when developing Tournamention and, before that, [Condemned Souls](https://github.com/duckweedstudios/natebot). Stop me if you've heard this one before: once you had a bit of an idea of what you were doing, there were so many ways that all WORKED, to be sure; but not without the caveat of opening up a file you wrote a week ago and thinking, "What the hell was I doing? *such and such* would've been so much better!", ad infinitum -- and let's not even get started on working with others, where you get ego and blame involved. Perhaps to some extent us developers are never immune to this phenomenon, but with time on my hands, experience under my belt, and a keen notice that popular tech and entertainment players like [Midjourney](https://docs.midjourney.com/docs/midjourney-discord) and [Fortnite](https://www.fortnite.com/news/introducing-the-fortnite-leaderboard-in-discord) have been rolling out their own Discord bots, I sought a solution.

# The Architecture
## A Demonstrative Example
*The following is adapted from [PR #46](https://github.com/duckweedstudios/tournamention/pull/46), which I might recommend looking at if not for the fact that all the relevant bits are already in this section below. I also added emoji "summaries" to possibly help you keep your focus.*

Suppose we want to create new functionality for some use-case we're calling "foo" by adding code to our frontend.

🤔💭 I've envisioned a quite ideal form of a SOLID Discord slash command architecture for the representative "foo" feature as follows, just one of many kinds of frontends for shared core features of the bot:
```typescript
const fooCommand = new CustomCommand(
  /* ... SlashCommandBuilder ... */,
  async (interaction: CommandInteraction) => {
    await fooSlashCommandReplyer(interaction);
  }
);
```
😮 And that's it for the function! It may seem extreme or like kicking the can down the road, but bear with me. This adheres to the SRP in that the only reason for this to change is for a change to the command arguments, i.e. the SlashCommandBuilder stuff.

```typescript
const fooSlashCommandReplyer = async (interaction: CommandInteraction): Promise<void> => {
  const describedOutcome = await fooSlashCommandOutcomeDescriber(limitCommandInteraction(interaction));
  interaction.reply({ content: describedOutcome.userMessage, ephemeral: describedOutcome.ephemeral });
});
```

👏 Again, simple in this step, but that's because the Discord.js library does a lot for us. Another frontend's needs could be more complex. SRP here mandates here the only reason for `fooSlashCommandReplyer` to change is a change to the usage of the Discord.js library... well, sort of: that `limitCommandInteraction` just strips all but the necessary members from CommandInteraction as a least-privilege measure and to make replying further down the stack impossible. It's not important to the concept here.

🧩 You'll probably notice a rigid format for any `barSlashCommand`, `barSlashCommandReplyer`, and other pieces of the architecture emerging, and yes, we'll move towards using the beneficial OO principles later. This is just a case study on feature "foo" for now, matching the code used to complete the features in this PR.

💻📱📠 We still haven't departed from a space tightly coupled to the Discord slash command frontend, but you can (and should, because it's coming) imagine a quite different way of handling the results from any other `fooOtherFrontEndOutcomeDescriber` -- be that in a web interface, whatever's possible in the new "Message Commands" and "User Commands" in Discord, etc. A REST API would basically just be sending the JSON passed up from the describer to the user over HTTP, for example.

```typescript
// pseudocode, it's a bit more complicated in practice
const fooOutcomeSlashCommandDescriptions = new Map<FooStatus, (o: FooOutcome) => SlashCommandDescribedOutcome>([
  [FooOutcome.SUCCESS_1, (o: FooOutcome) => ({ userMessage: '✅ Foo barred!', ephemeral: true })],
  [FooOutcome.SUCCESS_2, (o: FooOutcome) => ({ userMessage: `✅ ${o.body.user} fooed bar ${o.body.target} successfully!`, ephemeral: true })],
  [FooOutcome.FAIL_1, (o: FooOutcome) => ({ userMessage: `❌ Foo was not barred. Value ${o.body.valueOne} is incompatible with ${o.body.valueTwo}.`, ephemeral: true })],
  /* ... */
);

const fooSlashCommandOutcomeDescriber = async (interaction: LimitedCommandInteraction): Promise<SlashCommandDescribedOutcome> => {
  const outcome = await fooSlashCommandValidator(interaction);
  if (fooOutcomeSlashCommandDescriptions.has(outcome.status)) return fooOutcomeSlashCommandDescriptions.get(outcome.status)!(outcome);
  // Fallback to trying default descriptions
  const defaultOutcome = outcome as Outcome<string>;
  if (defaultSlashCommandDescriptions.has(defaultOutcome.status)) {
      return defaultSlashCommandDescriptions.get(defaultOutcome.status)!(defaultOutcome);
  } else return defaultSlashCommandDescriptions.get(OutcomeStatus.FAIL_UNKNOWN)!(defaultOutcome);
};
```

👥 The term "outcome" is doing double-duty here in a conceptual sense, as you'll see with `SlashCommandDescribedOutcome` and `FooOutcome`. Whereas the latter is a "foo"-feature-specific blob of information (what/why/when/etc. across multiple possible fields) understood by any `fooSomeFrontEndOutcomeDescriber`, the former is an interface accepted by all `SlashCommandReplyer`s that provides members `userMessage: string` and `ephemeral: boolean` to inform them how to reply. The SR of this step is creating exactly that. For any `fooSomeFrontEndOutcomeDescriber`, the only task is to define a medium-appropriate description of what information to send back out regarding the success or failure. This code would be changed only to alter how it responds to some outcome, and it only needs to be changed in exactly one place.

🗺️ Making the Map's value a function rather than a string is what allows dynamic description definitions with little added syntactic complexity. Once the outcome's status is matched with one of the predefined description patterns, the value for that key is invoked with the outcome itself and the finalized description string is constructed using the data in the outcome body. Having these default Outcome types allows rapid prototyping of new commands in this system without the need to tear initial code down later, as well as reducing the amount of effectively identical Outcomes specific to some `foo` command just to encompass the general-case result descriptions. You'll see more on that below.

```typescript
const fooSlashCommandValidator = async (interaction: LimitedCommandInteraction): Promise<FooOutcome> => {
  // Validation logic goes here,
  // returning a new failure FooOutcome before even calling foo when validation fails.
  // Notice this is the only place where interaction's members are looked at before
  // being sent off to foo.

  return await foo(/* ... args ... */);
};
```

⬛ True to its name, the SR of this step is validation logic on the interaction's data. Validation logic may be shorter or longer, depending on feature "foo"'s requirements. In my implementation, sophisticated "constraint validation" logic is used here, which requires its own page of documentation. For the discussion on this architecture, it can just be black-boxed.

```typescript
// in src/types/outcome.ts
export type SlashCommandDescribedOutcome = {
  userMessage: string,
  ephemeral: boolean,
};

export enum OutcomeStatus {
  SUCCESS = 'SUCCESS', // generic success
  SUCCESS_MONO = 'SUCCESS_MONO', // success with one datapoint
  // ... other more specific SUCCESS outcomes with different data ...
  FAIL = 'FAIL', // generic failure
  FAIL_VALIDATION = 'FAIL_VALIDATION', // premature failure due to validation error
  FAIL_DNE_MONO = 'FAIL_DNE_MONO', // nonexistence failure with one datapoint, indicating that the target does not exist
  // ... other more specific FAIL outcomes with different data ...
  FAIL_UNKNOWN = 'FAIL_UNKNOWN', // failure with unknown reason
}

export type OutcomeWithEmptyBody = {
    status: OutcomeStatus.SUCCESS | OutcomeStatus.FAIL | OutcomeStatus.FAIL_UNKNOWN,
    body: {},
};

export type OutcomeWithMonoBody<T> = {
    status: OutcomeStatus.SUCCESS_MONO | OutcomeStatus.FAIL_DNE_MONO,
    body: {
        data: T,
    },
};

// ... other outcome types ...

// union all outcomes for the composite Outcome type
export type Outcome<T> = OutcomeWithEmptyBody | OutcomeWithMonoBody<T> /* | ... other outcome types ... */;

// back in src/commands/foo.ts
enum FooSpecificStatus {
  SUCCESS_1,
  SUCCESS_2,
  FAIL_1,
  /* ... */
}

// union foo-specific statuses and general outcome statuses for an umbrella status composite type
type FooStatus = FooSpecificStatus | OutcomeStatus;

type FooSuccess1Outcome = {
  status: FooSpecificStatus.SUCCESS_1,
  body: {
    // ... some data ...
  },
}

// ... other foo-specific outcomes ...

// union foo-specific outcomes and general outcomes for an umbrella outcome composite type
type FooOutcome = FooSuccess1Outcome | /* ... other foo-specific outcomes ... */ | Outcome<string>;

const foo = async (/* ... args ... */): FooOutcome => {
  // business logic

  return outcome;
};
```

👧🏼🐻🐻🐻 We have some general Outcomes that includes the unknown error, simple OK, or other universal outcomes, as well as outcomes defined specifically for `foo`. This makes `FooOutcome` is as granular as needed, with the ability to capture any possible outcome scenario and be later used as a specification for the describer. There's probably an OO parallel to how this works, but I love this because it is leveraging a feature quite unique to TypeScript over something like Java, which is the robust type system much like what you'd see in a native functional programming language. JavaScript was originally made as a functional programming language, after all 😄. In this case, we are using composite types to rely on elsewhere to specify expectations and control logic flow with rigid type checking. It's intractable in plain JavaScript and Java alike -- we're in the Goldilocks zone with TypeScript!

📜 Notice that in our example some outcomes would probably provide some data like `user` and `target`. Information like this could almost certainly be retrieved directly from the `interaction` in the describer-space, but this must be avoided for the SRP and Open/Closed Principle to be followed! It's best to let everything be provided by the outcome object. Said succinctly, this protects the higher rungs of the architecture from being coupled to underlying implementation and thus breaking upon small changes.

And that's the architecture template of a slash command written to adhere closely to SOLID principles. Of course, it's not truly final -- there'd be a lot of repeated code if I had these as totally separate functions for features "foo", "bar", "baz", and so on. With a bit more abstraction, the end result would be a minimal-code DX for defining a slash command's frontend with a declarative, fill-in-the-blanks syntax (someone should make a library out of this!). In concept, though, this is sufficient for any slash command use case and ensures any one change to the architecture, should it occur, only needs to happen in one place in the codebase, whereas changes to one command also happen in only one place for that command.

## Architecture Diagram
It's a PNG, so I'd recommend opening in a new tab and zooming in on the image to help with the small text. Or you can just squint.
<img width="3461" alt="Tournamention Command Architecture" src="https://github.com/duckweedstudios/tournamention/assets/57969507/e4204794-de60-436a-94ce-b6f47c340aec">

## The Object-Oriented Adaptation
It's coming, just you wait...