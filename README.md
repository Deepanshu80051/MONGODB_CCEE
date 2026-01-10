# MONGODB_CCEEz
## Sort Notes - Must 
https://docs.google.com/document/d/1OqshYmMjGCijEk47tOMVsNlRnSAxB3CNQm2ngs4knf4/edit?tab=t.2knhtyjp2wmq
1. 2009 में 10gen company ने बनाया (अब MongoDB Inc.) -- Humongous
## CRUD Operations
## CAP
```
CAP का मतलब:

C = Consistency (सभी users को same time पर same data दिखे)
A = Availability (system हमेशा respond करे, भले ही कुछ servers down हों)
P = Partition Tolerance (network fail होने पर भी system काम करे)

नियम (The Rule):

आप एक साथ 3 में से सिर्फ 2 ही चुन सकते हैं
तीनों एक साथ नहीं हो सकते

Combinations (MCQs के लिए Important):

CA (Consistency + Availability)

सभी users को same data दिखे, system हमेशा available
Example: Traditional RDBMS (MySQL, PostgreSQL)
Problem: Network fail होने पर अच्छे से काम नहीं करता


CP (Consistency + Partition Tolerance)

सभी users को same data दिखे, network failures में भी काम करे
Example: MongoDB, HBase
Problem: कभी-कभी available नहीं हो सकता


AP (Availability + Partition Tolerance)

System हमेशा available, network failures में भी काम करे
Example: Cassandra, CouchDB
Problem: Users को temporarily अलग/पुराना data दिख सकता है



MCQ Tip: हर combination के examples याद रखें!
```
## Diff
```
Structured = Excel table (fixed columns)
Semi-Structured = Email (some fields, flexible content)
Unstructured = WhatsApp chat (completely free-form)
```
1. Inset
```
// insertOne() - ek document insert karo
db.students.insertOne({
  name: "Rahul",
  age: 22,
  city: "Delhi"
})
---------------
// insertMany() - kai documents ek saath insert karo
db.students.insertMany([
  { name: "Priya", age: 21, city: "Mumbai" },
  { name: "Amit", age: 23, city: "Bangalore" },
  { name: "Neha", age: 20, city: "Pune" }
])
```
2. Read/Find
```
// find() - sab documents return karta hai
db.students.find()

// Pretty format mein
db.students.find().pretty()
-----------------------
// Condition ke saath
db.students.find({ city: "Delhi" })

// Multiple conditions (AND)
db.students.find({ city: "Delhi", age: 22 })

// OR condition
db.students.find({
  $or: [
    { city: "Delhi" },
    { city: "Mumbai" }
  ]
})
--------------------------
// findOne() - pehla matching document return karta hai
db.students.findOne({ name: "Rahul" })
------------------------------
Projection
// Sirf name aur age chahiye (1 = include, 0 = exclude)
db.students.find({}, { name: 1, age: 1, _id: 0 })

// _id automatically include hoti hai, exclude karne ke liye 0 lagao
-----------------------------------

db.students.countDocuments({ city: "Delhi" })
```
3. Update
```
// updateOne() - pehla matching document update karo
db.students.updateOne(
  { name: "Rahul" },           // Filter
  { $set: { age: 23 } }        // Update
)
-------------------------------
// updateMany() - sare matching documents update karo
db.students.updateMany(
  { city: "Delhi" },
  { $set: { state: "Delhi NCR" } }
)
--------------------------------------
// replaceOne() - pura document replace kar do
db.students.replaceOne(
  { name: "Rahul" },
  { name: "Rahul", age: 25, city: "Noida", course: "MCA" }
)
```
Update Operators:

* $set - Field set/update karo
* $unset - Field remove karo
* $inc - Number increment karo
* $push - Array mein add karo
* $pull - Array se remove karo
```
// Increment age by 1
db.students.updateOne(
  { name: "Priya" },
  { $inc: { age: 1 } }
)

// Array mein value add karo
db.students.updateOne(
  { name: "Amit" },
  { $push: { hobbies: "cricket" } }
)

// Field remove karo
db.students.updateOne(
  { name: "Neha" },
  { $unset: { city: "" } }
)
```
4. Delete
```
// deleteOne() - pehla matching document delete karo
db.students.deleteOne({ name: "Rahul" })
------------------------------
// deleteMany() - sare matching documents delete karo
db.students.deleteMany({ city: "Delhi" })

// Sare documents delete karo (careful!)
db.students.deleteMany({})
--------------------
// Pura collection delete kar do
db.students.drop()
--------------
```
## UPSET
1. Update + Insert
2. Agar document milta hai to UPDATE karo
3. Agar document nahi milta to INSERT kar do
4. Ek hi operation mein dono kaam
5. Atomic operations chahiye (ek hi operation mein)
6. $setOnInsert sirf insert time pe kaam karta hai
```
db.collection.updateOne(
  { filter },
  { update },
  { upsert: true }  // Ye option lagao
)
--------------------
// Agar Rahul hai to age update, nahi hai to naya document insert
db.students.updateOne(
  { name: "Rahul" },
  { $set: { age: 23, city: "Delhi" } },
  { upsert: true }
)
--------------------------------
db.students.updateMany(
  { city: "Mumbai" },
  { $set: { state: "Maharashtra" } },
  { upsert: true }
)
```
## MONGODB Operators
```
https://docs.google.com/document/d/1OqshYmMjGCijEk47tOMVsNlRnSAxB3CNQm2ngs4knf4/edit?tab=t.0
-----------------------------------
// Age 25 se badi wale students
db.students.find({ age: { $gt: 25 } })

// Age 18 se 30 ke beech
db.students.find({ 
  age: { $gte: 18, $lte: 30 } 
})

// City Delhi ya Mumbai
db.students.find({ 
  city: { $in: ["Delhi", "Mumbai"] } 
})
--------------------------------
// AND - Age 25 AUR city Delhi
db.students.find({
  $and: [
    { age: 25 },
    { city: "Delhi" }
  ]
})

// OR - Age 25 YA city Delhi
db.students.find({
  $or: [
    { age: 25 },
    { city: "Delhi" }
  ]
})

// NOT - Age 25 se badi NAHI
db.students.find({
  age: { $not: { $gt: 25 } }
})
-------------------------
// Email field wale documents
db.students.find({ email: { $exists: true } })

// Age number type hai
db.students.find({ age: { $type: "number" } })
--------------------------------
// Hobbies mein cricket AUR coding dono hone chahiye
db.students.find({
  hobbies: { $all: ["cricket", "coding"] }
})

// Exactly 3 hobbies wale students
db.students.find({
  hobbies: { $size: 3 }
-----------------------------
// Array ka last element remove
db.students.updateOne(
  { name: "Neha" },
  { $pop: { hobbies: 1 } }  // 1 = last, -1 = first
)
-----------------------------
// Name 'R' se start hota hai
db.students.find({ 
  name: { $regex: /^R/ } 
})

// Name mein "kumar" hai (case insensitive)
db.students.find({ 
  name: { $regex: /kumar/i } 
})
})
```
## Sorting
```
db.collection.find().sort({ field: 1 })  // 1 = Ascending
db.collection.find().sort({ field: -1 }) // -1 = Descending
-------------------------
// Age ke basis par ascending
db.students.find().sort({ age: 1 })
// Result: age 18, 20, 22, 25...
-------------------------------------
// Age ke basis par ascending
db.students.find().sort({ age: 1 })
// Result: age 18, 20, 22, 25...
-------------------------------
// Top 5 highest marks
db.students.find().sort({ marks: -1 }).limit(5)

// Bottom 3 ages
db.students.find().sort({ age: 1 }).limit(3)
-------------------------------
// 2nd page ke liye (skip first 10)
db.students.find()
  .sort({ marks: -1 })
  .skip(10)
  .limit(10)
