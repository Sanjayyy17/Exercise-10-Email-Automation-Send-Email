# Exercise 10: Email Automation – Send Email

## Aim
To automate sending an email from a Gmail account using UiPath.

## Algorithm
1. Start the workflow.
2. Generate a Gmail App Password in Google Account Security.
3. Use `Send SMTP Mail Message` with Gmail SMTP settings, credentials, recipient, subject, and body.
4. Execute the workflow.
5. Stop.

## Procedure
1. Create project `Ex10_SendEmail` and install **UiPath.Mail.Activities**.
2. Add **Send SMTP Mail Message** with:
   - **Server:** `"smtp.gmail.com"`
   - **Port:** `587` (`StartTls`)
   - **Email:** `"your_email@gmail.com"`
   - **Password:** `"your_16_char_app_password"`
   - **To:** `"recipient@example.com"`
   - **Subject:** `"UiPath RPA Lab - Test Email"`
   - **Body:** `"Hello, this email was sent automatically using UiPath Studio."`
3. Run the workflow and check the recipient's inbox.

## Output
The email is successfully sent via Gmail SMTP and received in the target inbox.

## Result
Thus, email automation using a Gmail account in UiPath was executed successfully.
