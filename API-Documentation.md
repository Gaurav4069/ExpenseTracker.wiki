# API Documentation

## Authentication
POST /api/auth/register – Register user  
POST /api/auth/login – Login user  

## Groups
POST /api/groups/create – Create a group  
GET /api/groups – Get all user groups  
POST /api/groups/add-member – Add member to group  

## Expenses
POST /api/expenses/add – Add expense  
GET /api/expenses/:groupId – Get group expenses  
PUT /api/expenses/update/:id – Update expense  
DELETE /api/expenses/delete/:id – Delete expense  
