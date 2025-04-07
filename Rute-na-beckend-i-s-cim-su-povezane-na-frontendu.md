Ovdje upisite rute na beckendu i s cim su spojene na front endu.

            Beckend (localhost:3000/):                                                                           Frented:
    - POST /api/user/register - Register user                                      
    - POST /api/auth/login - User login                                      
    - PATCH /api/users/:id/approve - Approve user (admin only)             
    - PATCH /api/users/:id/suspend - Suspend user (admin only)               
    - DELETE /api/users/:id - Delete user (admin only)      
    - GET api/users (admin only za pregled svega u bazi)