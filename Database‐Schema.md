# Database Schema

## User Schema
{
  name: String,
  email: String,
  password: String,
  groups: [ObjectId]
}

## Group Schema
{
  name: String,
  members: [ObjectId],
  expenses: [ObjectId]
}

## Expense Schema
{
  title: String,
  amount: Number,
  paidBy: ObjectId,
  splitBetween: [ObjectId],
  groupId: ObjectId,
  createdAt: Date
}
