# ADR

[What is this?](https://github.com/joelparkerhenderson/architecture-decision-record)

[ADR of frontend](https://github.com/itk-dev/aapodwalk/wiki/ADR)

| Decision      | Decision date | Comments |
| ------------- | ------------- | -------- |
|  Create a frontend with react and an api with symfony | 23-10-2022 | We chose to do this to promote decoupling, hoping to make it easier to maintain, scale, and evolve the individual parts of the system independently, and in the hope that a user will use the api for creating entities |
| Language: Danish (can easily be changed) | 23-10-2022 | Even though we dream big, we know that this probably should start out being in Danish |
| Use Symfony for api | 23-10-2022 | Because this is what our teams is most experienced in  |
| Have content be tagged | 23-10-2022 | To be able to limit the data in the frontend and filter the data, we created tags |
| Change flow of creating route, add points within route instead of separately | 16-12-2024 | We speculate that perhaps the users can benefit from having points separately of a route some day, which this decision has an impact on |




