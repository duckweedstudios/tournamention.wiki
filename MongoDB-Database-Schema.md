# MongoDB Database Schema
_All required fields are marked with_ !_, and optional fields are marked with_ ?_. Note that all fields are "required", including those marked optional, meaning all properties listed should be present. Optional fields are for the limited purpose of allowing a value of null._

### Challenge: Collection
* name!: string
  * unique within containing Tournament document
* description!: string
* difficulty?: Ref\<Difficulty> or null
* game!: string
* visibility!: boolean

### Contestant: Collection
* userID!: string
* guildID!: string
  * compound unique index on (userID, guildID) means a member has one profile per guild

### Difficulty: Collection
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

### ReviewNote: Collection
* judgeID!: Ref\<Judge>
* note!: string
* status!: SubmissionStatus == enum { Pending, Accepted, Rejected }

### Submission: Collection
* challengeID!: Ref\<Challenge>
  * indexed on
* contestantID!: Ref\<Contestant>
  * indexed on
* proof!: string
* reviewNotes!: Ref\<ReviewNote>[]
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
* challenges!: Ref\<Challenge>[]
* difficulties!: Ref\<Difficulty>[]