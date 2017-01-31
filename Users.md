## User Types

* 1 = Anonymous
* 2 = Student
* 3 = Teacher
* 4 = Admin


Anonymous
* can register
* can see public content

Student
* can enroll to courses and learn
* includes Anonymous

Teacher
* can manage courses
* includes Student and Anonymous

Admin
* can manage users
* includes Teacher, Student and Anonymous -> after a fresh installation the admin can directly start creating content without creating additional users

