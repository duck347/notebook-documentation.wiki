We should have protocols to define a note:

```
protocol Noteable {
   id: Int

   title: String

   body: String?

   voiceMessage: String?

   image: String?

   location: CLLocation? (getter only)

   latitude: Double?

   longitude: Double?

   date: TimeInterval

   tag: Set<NoteTag>
}

enum NoteTag {
   case text
   case voice
   case custom(String)
   case alarm
}

protocol ReminderProtocol {
   id: Int

   name: String

   notes: String?

   priority: ReminderPriority

   date: TimeInterval

   location: `CLLocation?` (getter only)

   latitude: `Double?`

   longitude: `Double?` 

   tag: Set<ReminderTag>?

   lists: [ListProtocol]?
   
}

enum ReminderTag {
   case work
   case personal
   case anniversary
   case custom(String)
}

enum ReminderPriority {
   case low
   case medium
   case high
}

protocol ListProtocol {
   id: Int
   name: String
   type: ListType
   tag: Set<ListTag>
}

enum ListTag {
   case shopping
   case headnotes
   case custom(String)
}

enum ListType {
   case bullets
   case numbers
   case checkBox
}

```
