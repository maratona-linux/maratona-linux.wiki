As soon as the warmup is over, follow these steps:

### Secure the Contest Room

1. **Remove Team Members**:
   - Remove all team members from the contest rooms.
   - Ensure that access is controlled and restricted to the organization group only.

### Clean the Home Directory

2. **Execute Clean-Home Procedure**:
   - There are two methods to clean the home directories of the computers:
     - **Method 1: Using hotconfig**:
       1. Access the system `hotconfig`.
       2. Select all computers in the site.
       3. Execute the `clean-home` procedure.
![hotconfig-clean-home](https://github.com/user-attachments/assets/7c8dfbaf-ce7f-4678-b084-5e2626f3da96)
       4. Hit the "Send Command" Button.

     - **Method 2: Individually on Each Computer** (only if the first method has issues):
       1. Open a terminal on each computer.
       2. Execute the command as the `icpc` user (no need to change users):
   
       ```bash
       clean-home-now
       ```

### Prepare for the Official Competition

3. **Put Computers in Wait Mode**:
   - Access the `hotconfig` site.
   - Select all computers.
   - Select the "Screen Lock".
![hotconfig-screenlock](https://github.com/user-attachments/assets/1661ad7c-77be-46d1-ab7c-4c1eef37711c)
   - Hit the "Send Command" Button.


### Distribute Materials

5. **Distribute Question Booklets**:
   - Place three copies of the question booklets near each team’s computer.
   - Ensure these booklets remain untouched until the official competition begins. 

By following these steps, you can ensure that the competition environment is properly reset and ready for the official contest.