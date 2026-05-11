**User:** 
I need to add a new button to the hero section. Make it blue. Also, when I run tests, you keep running the migrations first and it takes forever. Stop doing that.

**AI:** 
*Updates code to add a blue button.* 
I've added the blue button. I understand about the migrations; I won't run them automatically before tests anymore.

**User:**
Thanks. By the way, the staging API failed again. I figured it out: the legacy auth service requires the "Bearer" prefix to be exactly "Bearer " with a space, but we were sending "BEARER ". 

**AI:**
Ah, good catch on the auth service. I've updated the API client to use the correct casing.

**User:**
Awesome. Run the feedback-skill.

**AI:**
*Using feedback-skill...*
FEEDBACK.md updated in project root:
- **2 added** 
- **0 updated** 
- **0 removed**
- **3 unchanged**

*(Note: The AI ignored the "blue button" instruction because it is a single-task constraint, but extracted the migration rule and the auth token quirk.)*
