# MongoDB Database Schema
_All required fields are marked with _!_. Note that "required" does not imply it must have a meaningful value, only that the field must exist with SOME value, such that e.g. reading on that field produces a value rather than an error. This means whether a field is required is separate from whether the frontend application will consider it required. Optional fields, if they exist, will be marked with _?_._

### Challenge: Model within Tournament
* name!: string
  * unique within containing Tournament document
* description!: string
* difficulty!: Ref<Difficulty>
* game!: string
* visibility!: boolean

### Contestant: Collection
* userID!: string
* guildID!: string
  * compound unique index on (userID, guildID) means a member has one profile per guild

### Difficulty: Model within Tournament
* emoji!: string
  * unique within containing Tournament document
* pointValue!: number

### GuildSettings: Collection
***This schema is particularly subject to change as more configurable options are added!***
* guildID!: string
* getCurrentTournament(): Tournament | null
  * Returns the most recently created, active Tournament for the server, to be considered the default Tournament in commands

### Judge: Collection
* userID!: string
  * indexed on
* guildID!: string
  * indexed on
  * compound unique index on (userID, guildID) means a member has one Judge profile per server
* isActiveJudge!: boolean

### ReviewNote: Model within Submission
* judgeID!: Ref<Judge>
* note!: string
* status!: SubmissionStatus == enum { Pending, Accepted, Rejected }

### Submission: Collection
* challengeID!: Ref<Challenge>
  * indexed on
* contestantID!: Ref<Contestant>
  * indexed on
* proof!: string
* reviewNotes!: ReviewNote[]
* status<virtual>(): SubmissionStatus

### Tournament: Collection
* guildID!: string
  * indexed on
* name!: string
  * indexed on
  * compound unique index (guildID, name) means names are unique within a server
* photoURI!: string
* active!: boolean
* statusDescription!: string
* visibility!: boolean
* duration!: string
* challenges!: Challenge[]
* difficulties!: Difficulty[]