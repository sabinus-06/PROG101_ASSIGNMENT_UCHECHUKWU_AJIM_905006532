# PROG101_ASSIGNMENT_UCHECHUKWU_AJIM_905006532
 A simple reporting system for water-point problems. It records each issue and the number of people affected, then marks the report as high priority when 100 or more people are affected.
<img width="565" height="757" alt="Screenshot 2026-12-16 at 16-13-39 ccc - prog pdf" src="https://github.com/user-attachments/assets/77dd84a7-abb5-475f-acd6-27f3f26d17fb" />
<img width="1221" height="834" alt="Screenshot 2026-12-16 at 16-11-14 ccc - prog pdf" src="https://github.com/user-attachments/assets/dab287ab-9806-4ab9-bff2-98c1802809b2" />
<img width="459" height="732" alt="Screenshot 2026-12-16 at 16-09-04 ccc - prog pdf" src="https://github.com/user-attachments/assets/25d91c9f-eb36-4295-9972-10e4ab064b6e" />
BEGIN
 
   SET totalReports = 0
 
   REPEAT
       INPUT communityName
       INPUT waterPointID
       INPUT problemDescription
       INPUT peopleAffected
 
       WHILE communityName is empty OR waterPointID is empty
             OR peopleAffected <= 0
           DISPLAY "Please enter valid information."
           INPUT communityName
           INPUT waterPointID
           INPUT problemDescription
           INPUT peopleAffected
       END WHILE
 
       IF peopleAffected >= 100 THEN
           SET priority = "High"
       ELSE
           SET priority = "Normal"
       END IF
 
       SAVE communityName, waterPointID, problemDescription,
            peopleAffected, priority
 
       SET totalReports = totalReports + 1
       DISPLAY "Report saved. Priority: ", priority
 
       DISPLAY "Would you like to enter another report? (Yes/No)"
       INPUT anotherReport
 
   UNTIL anotherReport = "No"
 
   DISPLAY "Total reports received: ", totalReports
   DISPLAY "Thank you for submitting your reports."
 
END
