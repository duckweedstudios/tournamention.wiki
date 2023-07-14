# Use Cases, Terminology, and Specification
(draft)

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](http://www.ietf.org/rfc/rfc2119.txt).

## Terminology
* **Tournament**: a set of Challenges. For example, Jake's "Summer Sale Fest 2023" is one Tournament, as opposed to a "Winter Sale Fest 2023" Tournament. It:
  * MAY be the default Tournament, which is automatically created when a Challenge is created while there is no Tournament. It has an Active Status with Shown Visibility. <-- ***We should probably just require creating a Tournament first.***
  * MUST have a _Tournament Status_: whether the Tournament is accepting submissions or not and why. _Tournament Status_:
    * MUST be either Active or Inactive.
    * MAY have a custom description, e.g. "The event is over" or "On a temporary pause" or "Coming soon!"
  * MUST have a **Visibility**: whether the Tournament (including all Challenges in the Tournament) are shown to Contestants.
  * MAY have a _Duration_: simply a description of when the Tournament is occurring. _Duration_ MUST NOT impose any functionality.
* **Challenge**: an objective for Participants to complete as part of a Tournament. It:
  * MUST have a **Tournament**.
  * MUST have a _Game_: The game (or other medium, e.g. "IRL") the challenge is for, e.g. "Dark Souls 3".
    * A challenge MAY have multiple games, e.g. "Dark Souls, Dark Souls 2, Dark Souls 3".
  * MUST have a _Name_: A short, descriptive, distinct name, e.g. "Dancer SL1 Club Only No Parry".
  * MUST have a _Description_: The complete description of the challenge, including restrictions, rules, etc., e.g. "Defeat Dancer of the Boreal Valley at SL1 using the starting club without parrying".
  * MUST have a **Difficulty**
  * MUST have a **Visibility**: A Challenge is visible to Contestants if and only if the Tournament and Challenge itself are Shown.
* **Difficulty**: A category for Challenges representing relative difficulty. It:
  * MAY be the default difficulty, which has the name "Challenge", no emoji, and a point value of 1.
    * Otherwise, it MUST be different from the default difficulty, meaning it MUST have an emoji and MAY have a point value of any non-negative integer.
  * MUST have a _Point Value_: the non-negative integer point value awarded when the challenge is completed.
  * MUST have an emoji, e.g. 🔥 or 💀, if it not the default difficulty.
* **Visibility**: whether a Tournament or Challenge is Shown or Hidden to Contestants.
* **Submission**: A Contestant's entry to a Challenge. It:
  * MUST have a _Submission Status_ of either Pending, Approved, or Rejected.
    * The _Submission Status_ MUST be able to be changed by a Judge if and only if the Tournament is Active.
  * MAY contain _Proof_ in the form of a link, e.g. to a Discord message or external site like a YouTube video or Twitch clip.
  * MAY have a _Review Note_: used for Judges to comment on a Submission, such as to give a rejection reason. 
    * The _Review Note_ MAY be updated without changing the _Submission Status_.

## Actors
Judge:
* A Judge MUST be able to create or modify Tournaments
* A Judge MUST be able to create and modify Challenges
* A Judge MUST be able to review Submissions
* A Judge MUST have full visibility of all Tournaments and Challenges
* A Judge MUST also be a Contestant. They MAY be able to judge their own Submissions.
  * If there is only one Judge, they MUST be able to judge their own Submissions.

Contestant:
* A Contestant MAY be able to see Tournaments and Challenges, depending on visibility.
* A Contestant MUST be able to create Submissions for Challenges they can see.

Any User:
* Any user MUST be able to see another user's Submissions to Challenges which are Shown.

Admin:
* An Admin is defined as any user with the Administrator Discord permission.
* An Admin MUST be able to configure the server's settings
* An Admin MUST be able to configure Judges
* An Admin MAY be a Judge. By default, the server creator is the only Judge.

## TODO
* How can we allow other types of Challenges besides simple completed/not completed, like in the case of "Get the highest score" or "Extra bounty for the first one to complete this"?