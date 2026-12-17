# 👋 Welcome to my app

```sql
SELECT * FROM projects WHERE id = 'study_buddy'
```
{: .query bind="projects" #my_project }

**{= my_project.first.name }**  {= my_project.first.story }
I chose Study Buddy because, as a college student, there were many times when I struggled with my coursework and needed help from someone who had already taken the class. I wanted to build something that would make it easier for students to connect with each other.

My aim: Social impact. I want to help college students find academic support without having to spend a lot of money on tutoring.

My twist: I want to build this app specifically for UWM students, where they can find study partners based on their courses, availability, and subjects they need help with.

