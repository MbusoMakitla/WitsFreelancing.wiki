Script name: Rate.php
Inputs:
➢ Name: ACTION
➢ Priority: 1st
Types OF ACTION inputs
Input:
➢ 0 (rate)
➢ 8 (view rate)
Description Action Input
a) 0 (rate)
➢ Inputs
• JOB_ID (INT)
• RATER (INT, 0 FOR EMPLOYER MAKING THE RATING, 1 FOR EMPLOYEE
MAKING RATING)
• RATING(INT)
➢ Constraints
• All inputs required and cannot be null
➢ Output
• Return Codes
Return Codes
➢ 0 – ACTION FAILED
➢ 1 – ACTION SUCCESS