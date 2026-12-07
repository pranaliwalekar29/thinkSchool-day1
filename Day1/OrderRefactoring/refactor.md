the original code contains multiple deisign issues.mostof the logic is cluttred at asmane place.ALl the deficulties are making the code non-readable,hard to understand.In the conclusion its not according to the design standreds.
the task is to improve architecture , seperate the responsiblities as eveerything is clutttred at a place.
have to imlplement proper dependancy injection
introduse asynchronous db operation
Error handling

---

_code smellls_

_1 .Mixed responsibilities_
observation - Database operations, business rules and HTTP response construction are implemented together.
fix - Introduce separate Controller, Service and Repository layers.

_2 .Entity Framework Access in Controller_
observations - The controller directly accesses Products, Orders and other database entities through AppDbContext.
fix -Introduce IOrderRepository and move database operations into its implementation.

_3. GOd method_
observations - The Post method handles customer validation, product verification, stock checking, pricing, discount calculation, shipping calculation, database operations and HTTP responses.
fix - The method is difficult to maintain and changes to one business rule can affect unrelated functionality.

_4.synchronous data operations_
observations - async post actions using sync operations lile ToList(),SaveChanges() etc
fix -replace synchronous operations with asynchronous ones

_5.Empty exception handlers_
observations - teh code has several empty catch blocks
fix -Remove unnecessary exception handlers. Where handling is necessary, catch specific exceptions and log them

_6.Weakly Typed API Response_
observations -The endpoint is returning Task<object> and constructs an anonymous response object.
fix - Introduce a dedicated CreateOrderResponse DTO and use an explicitly typed HTTP response.

_7.dependencies are declarted inside the methods_
observations - ILogger<OrderController> is manually resolved through HttpContext.RequestServices.
fix - Use constructor dependency injection for logging and other required services.

_8.Incomplete Discount Implementation_
observations - The FREESHIP discount code sets the discount amount to zero but does not actually waive the shipping charge.
fix -Implement discount rules explicitly and test

_9.Customers cannot purchase the full available inventory._
observations - The condition product.Stock <= req.Quantity rejects an order when the requested quantity exactly matches the available stock.
fix - Change the condition to reject only when available stock is less than requested quantity.

_10.no proper crosschecking wetaher the data is available or not before accessing it_
observations - The code accesses request.Customer.Name and other nested properties without first validating that the objects exist.
fix - Validate the request and nested objects before accessing their properties.

_11.unnecessary database loading_
observations - The implementation loads all products using \_db.Products.ToList()
fix - Query only the products requested in the current order.

_12.Missing Concurrency_
observation - Product stock is checked and modified without an explicit concurrency strategy.
fix - Introduce appropriate transaction and concurrency controls for inventory updates.

**The application will be separated into the following layers:**

- Controller: Handles HTTP requests, response codes and request binding.
- Service: Handles order validation, pricing, discounts, shipping and business rules.
- Repository: Handles database queries, persistence and stock updates.
- DTOs: Define request and response contracts.
- Middleware: Handles unexpected exceptions centrally.
- Tests: Verify business logic and API behaviour.
