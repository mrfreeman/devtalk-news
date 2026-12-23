AWS announced shared branding for Amazon Cognito managed login on December 22. A user pool can now reuse the same sign-in design across as many as 100 app clients. Clients in the pool can also share their terms of use and privacy policy documents. AWS says the feature is available wherever Cognito managed login is offered, including through its API and CloudFormation.

The Cognito API reference describes what happens when you move a client to another style. The assignment changes in one operation, and Cognito keeps the previous style in the pool even when no clients use it. A team can record that style's ID before a rollout and reassign it if a test fails.

Consider a service with a customer portal and a separate staff dashboard in the same user pool. The team could attach a new style to a staging client, then check whether the sign-in form and error messages are readable on small screens and in dark mode. After those checks, it can move the customer portal onto the new style and give the staff dashboard its own release schedule.

Once several clients point to one style, an edit to that style reaches all of them. For the next redesign, creating a second style gives the team a way to test it with one client before exposing everyone to the change. Review the document assignments separately, especially when clients display different privacy notices.

https://aws.amazon.com/about-aws/whats-new/2026/12/cognito-shared-branding/
