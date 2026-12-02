# Weekly report: 30/11/2026 to 06/12/2026
Questions that may come up during the report: [weekly_30-11_06-12_questions_en.md](weekly_30-11_06-12_questions_en.md)

Here is my report for this week.

First, synchronous and asynchronous communication between services. I learned what it is, its strengths and weaknesses, and when to use it. I also covered how to debug and monitor each style, and why a hybrid of the two is usually the best choice.

//////////////// Sync means one service calls another and waits for the answer. Async means a service sends an event and moves on, and the receiver handles it later

Second, the microservice architecture pattern. It answers one question: how should we split an application into parts that can be deployed independently? I looked at the forces that push us to split or to keep things together, the solution, its benefits and drawbacks.
