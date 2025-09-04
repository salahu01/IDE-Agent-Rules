# Cursor Clean Code Rules for Dart/Flutter

_Based on "Clean Code: A Handbook of Agile Software Craftsmanship" by Robert C. Martin (Uncle Bob)_

_Adapted for Dart and Flutter development with language-specific examples and best practices_

## The Core Rule

**"Writing clean code is what you must do in order to call yourself a professional. There is no reasonable excuse for doing anything less than your best."**

## Chapter 1: What is Clean Code?

### Clean Code is:

- **Readable** - Easy to understand
- **Simple** - Does one thing well
- **Testable** - Can be verified
- **Maintainable** - Easy to change

### The Boy Scout Rule

**"Leave the campground cleaner than you found it."**

- Always clean up code when you see it
- Fix small issues as you encounter them
- Don't let messes accumulate

### Why Clean Code Matters

- Bad code slows down development
- It creates technical debt that grows over time
- Eventually, it becomes impossible to add new features
- The only solution is often a complete rewrite

## Chapter 2: Meaningful Names

### The Rule: Names Should Reveal Intent

- Choose clarity over brevity
- A name should answer "What does this do?"

**Examples:**

```dart
// Good - clear intent
final daysSinceCreation = getDaysSinceCreation();
final isUserActive = checkUserActiveStatus();

// Bad - unclear intent
final d = getDays();
final flag = checkStatus();
```

### Avoid These Naming Mistakes:

- **Disinformation**: Names that suggest something false
- **Number Series**: `data1`, `data2`, `data3`
- **Noise Words**: `userInfo`, `userData`, `userDetails`
- **Single Letters**: Only use for loop counters (`i`, `j`, `k`)

### Naming Conventions:

- **Classes**: Use nouns (Customer, Order, User)
- **Methods**: Use verbs (getUser, createOrder, validateInput)
- **Constants**: Use UPPER_CASE (MAX_RETRY_COUNT, DEFAULT_TIMEOUT)
- **Booleans**: Start with "is", "has", "can" (isActive, hasPermission, canEdit)

## Chapter 3: Functions

### The Rule: Functions Should Be Small

- Functions should rarely be longer than 20 lines
- Functions should rarely be longer than 10 lines
- **The first rule of functions: They should be small**

### Function Guidelines:

- **Do One Thing**: Each function should have a single responsibility
- **Descriptive Names**: Long names are better than short, unclear ones
- **Few Arguments**: Zero arguments is best, one is good, two is acceptable, three should be avoided

**Example of a Good Function:**

```dart
double calculateOrderTotal(Order order) {
  final subtotal = calculateSubtotal(order.items);
  final tax = calculateTax(subtotal, order.taxRate);
  final shipping = calculateShipping(order.shippingMethod);

  return subtotal + tax + shipping;
}
```

**Example of a Bad Function:**

```dart
void processOrder(Order order) {
  // This function does too many things!
  validateOrder(order);
  calculateTotal(order);
  saveToDatabase(order);
  sendEmail(order);
  updateInventory(order);
  logTransaction(order);
}
```

## How to Use These Rules

1. **Start Small**: Pick one rule and practice it today
2. **Be Consistent**: Apply the same rule everywhere in your code
3. **Refactor Gradually**: Don't try to fix everything at once
4. **Practice Daily**: Clean code is a skill that improves with practice

## Remember

- **You are writing code for other developers** (including future you)
- **Code should be self-documenting**
- **Comments should explain "why," not "what"**
- **Take pride in your craftsmanship**

---

_These rules are based on the principles from "Clean Code" by Robert C. Martin. For the complete guide, read the book!_

## Chapter 4: Comments

### The Rule: Comments Are Usually Lies

- **Comments do not make up for bad code**
- **Code should be self-documenting**
- **Comments get out of sync with code over time**

### When Comments Are Good:

**Legal Comments:**

```dart
// Copyright 2024 Company Name
// Licensed under the MIT License
```

**Explaining Intent:**

```dart
// We need to round down to avoid exceeding the maximum allowed value
final adjustedAmount = (amount * 100).floor() / 100;
```

**Warning of Consequences:**

```dart
// WARNING: This function modifies the global state
// Make sure to call resetState() after use
void processGlobalData() {
  /* ... */
}
```

**TODO Comments:**

```dart
// TODO: Implement caching for better performance
UserData getUserData(String id) {
  /* ... */
}
```

### When Comments Are Bad:

**Mumbling (Unclear):**

```dart
// Bad - unclear what this means
// Process the data
void process() {
  /* ... */
}

// Good - clear what it does
void validateUserInput() {
  /* ... */
}
```

**Redundant Comments:**

```dart
// Bad - comment just repeats the code
final user = getUser(); // gets the user

// Good - no comment needed, code is clear
final user = getUser();
```

**Commented-Out Code:**

```dart
// Bad - dead code that confuses readers
// void oldWay() {
//     return processData();
// }

// Good - delete it or use version control
void newWay() {
  return processData();
}
```

**Journal Comments:**

```dart
// Bad - change history belongs in version control
// 2024-01-15: Added user validation
// 2024-01-20: Fixed bug with email format
bool validateUser(User user) {
  /* ... */
}
```

### The Bottom Line:

- **Write code that doesn't need comments**
- **Use comments only when you cannot express yourself in code**
- **Comments should explain "why," not "what"**

## Chapter 5: Formatting

### The Rule: Code Formatting is About Communication

- **Formatting is about communication**
- **Code should be easy to read**
- **Consistent formatting helps team collaboration**

### Vertical Formatting:

**The Newspaper Metaphor:**

- Code should read like a newspaper article
- Most important concepts at the top
- Details at the bottom
- Each function should be followed by those at the next level of abstraction

**Vertical Openness Between Concepts:**

```dart
// Good - concepts are separated
class UserService {
  // Public methods first
  Future<User> createUser(UserData userData) async {
    return await _userRepository.create(userData);
  }

  Future<User> getUser(String id) async {
    return await _userRepository.findById(id);
  }

  // Private methods last
  void _validateUserData(UserData userData) {
    // validation logic
  }
}
```

**Vertical Density:**

```dart
// Good - related code is grouped together
double calculateTotal(List<Item> items) {
  final subtotal = items.fold(0.0, (sum, item) => sum + item.price);
  final tax = subtotal * TAX_RATE;
  return subtotal + tax;
}

// Bad - unrelated code mixed together
double calculateTotal(List<Item> items) {
  final subtotal = items.fold(0.0, (sum, item) => sum + item.price);

  // Unrelated code here
  final user = getCurrentUser();
  logUserAction(user, "calculate_total");

  final tax = subtotal * TAX_RATE;
  return subtotal + tax;
}
```

### Horizontal Formatting:

**Line Length:**

- Keep lines under 120 characters
- Break long lines at logical points
- Use proper indentation

**Good Example:**

```dart
// Good - readable line length
final user = await userService.createUser(
  UserData(
    name: "John Doe",
    email: "john@example.com",
    age: 30,
  ),
);

// Bad - too long line
final user = await userService.createUser(
  UserData(
    name: "John Doe",
    email: "john@example.com",
    age: 30,
    role: "customer",
    department: "engineering",
  ),
);
```

**Indentation:**

```dart
// Good - consistent indentation
if (user.isActive) {
  if (user.hasPermission) {
    final result = processUser(user);
    if (result.success) {
      saveResult(result);
    }
  }
}

// Bad - inconsistent indentation
if (user.isActive) {
  if (user.hasPermission) {
    final result = processUser(user);
    if (result.success) {
      saveResult(result);
    }
  }
}
```

### Team Rules:

- **Use a consistent formatting style across your team**
- **Automate formatting with tools like `dart format`, `flutter analyze`, or your IDE**
- **Don't argue about formatting - let tools handle it**
- **Follow the official Dart style guide and Flutter conventions**

### Uncle Bob's Formatting Rules:

1. **Use consistent indentation**
2. **Use consistent spacing**
3. **Use consistent naming**
4. **Use consistent structure**
5. **Let your IDE format your code automatically**

## Chapter 6: Objects and Data Structures

### The Rule: Objects Hide Data, Data Structures Expose Data

### Dart/Flutter Specific Guidelines:

- **Use `final` for immutable variables and `const` for compile-time constants**
- **Prefer named constructors and factory constructors for complex object creation**
- **Use getters and setters to control access to object properties**
- **Leverage Dart's strong typing and null safety features**
- **Use `late` initialization when appropriate, but be careful with null safety**
- **Prefer composition over inheritance in Flutter widgets**
- **Use `StatelessWidget` when possible, only use `StatefulWidget` when state is needed**

- **Objects hide their data behind abstractions**
- **Data structures expose their data and have no meaningful behavior**
- **Choose based on what you want to hide or expose**

### Objects vs Data Structures:

**Objects (Hide Data):**

```dart
// Good - object hides internal data
class Circle {
  final double _radius;
  final Point _center;

  Circle(this._radius, this._center);

  double get area => pi * _radius * _radius;

  bool contains(Point point) {
    final distance = _center.distanceTo(point);
    return distance <= _radius;
  }
}

// Usage - we don't know how data is stored
final circle = Circle(5, Point(0, 0));
final area = circle.area;
```

**Data Structures (Expose Data):**

```dart
// Good - data structure exposes data
class Point {
  final double x;
  final double y;

  const Point(this.x, this.y);
}

class Rectangle {
  final double width;
  final double height;
  final Point topLeft;

  const Rectangle(this.width, this.height, this.topLeft);
}

// Usage - we directly access the data
double calculateArea(Rectangle rect) {
  return rect.width * rect.height;
}

Rectangle moveRectangle(Rectangle rect, double dx, double dy) {
  return Rectangle(
    rect.width,
    rect.height,
    Point(rect.topLeft.x + dx, rect.topLeft.y + dy),
  );
}
```

### The Law of Demeter:

**"Don't talk to strangers"** - Only talk to your immediate friends

**Bad Example (Train Wreck):**

```dart
// Bad - violates Law of Demeter
final city = customer.getAddress().getCity().getName();
final street = customer.getAddress().getStreet().getNumber();

// Good - encapsulate the behavior
final city = customer.getCity();
final street = customer.getStreetNumber();
```

**How to Fix:**

```dart
class Customer {
  final Address _address;

  Customer(this._address);

  String getCity() {
    return _address.getCity();
  }

  String getStreetNumber() {
    return _address.getStreetNumber();
  }
}
```

### Data Transfer Objects (DTOs):

- **Simple containers for data**
- **No behavior, just data**
- **Used for transferring data between layers**

```typescript
// Good - simple DTO
interface UserDTO {
  id: string;
  name: string;
  email: string;
  createdAt: Date;
}

// Bad - DTO with behavior
class UserDTO {
  id: string;
  name: string;
  email: string;
  createdAt: Date;

  // Don't add methods to DTOs
  isValid(): boolean {
    return this.email.includes("@");
  }
}
```

## Chapter 7: Error Handling

### The Rule: Use Exceptions, Not Return Codes

- **Exceptions separate error handling from normal code**
- **Return codes force immediate error handling**
- **Exceptions allow you to handle errors at the appropriate level**

### Prefer Exceptions to Return Codes:

**Bad Example (Return Codes):**

```dart
// Bad - return codes force immediate handling
double? divide(double a, double b) {
  if (b == 0) {
    return null; // Error code
  }
  return a / b;
}

// Usage - must check every time
final result = divide(10, 0);
if (result == null) {
  print("Division by zero");
} else {
  print(result);
}
```

**Good Example (Exceptions):**

```dart
// Good - exceptions separate error handling
double divide(double a, double b) {
  if (b == 0) {
    throw DivisionByZeroError("Cannot divide by zero");
  }
  return a / b;
}

// Usage - clean normal path
try {
  final result = divide(10, 0);
  print(result);
} catch (error) {
  print("Error: ${error.toString()}");
}
```

### Write Your Try-Catch-Finally First:

- **Start with error handling, then add the happy path**
- **This ensures you think about errors from the beginning**

```dart
// Good - error handling first
void processFile(String filename) {
  File? file;

  try {
    file = openFile(filename);
    final content = readFile(file);
    processContent(content);
  } catch (error) {
    logError("Failed to process file $filename: $error");
    rethrow;
  } finally {
    file?.close();
  }
}
```

### Use Unchecked Exceptions:

- **Checked exceptions violate the Open/Closed Principle**
- **They force callers to know about implementation details**
- **Use unchecked exceptions for recoverable errors**

### Provide Context with Exceptions:

```dart
// Bad - no context
void processUser(String userId) {
  if (!userExists(userId)) {
    throw Exception("User not found");
  }
}

// Good - provides context
void processUser(String userId) {
  if (!userExists(userId)) {
    throw UserNotFoundError("User with ID '$userId' does not exist");
  }
}
```

### Don't Return Null:

- **Null creates null pointer exceptions**
- **Return empty objects or throw exceptions instead**

```typescript
// Bad - returns null
function findUser(id: string): User | null {
  const user = database.findUser(id);
  return user || null;
}

// Good - returns empty object or throws
function findUser(id: string): User {
  const user = database.findUser(id);
  if (!user) {
    throw new UserNotFoundError(`User '${id}' not found`);
  }
  return user;
}

// Alternative - return empty object
function findUser(id: string): User {
  const user = database.findUser(id);
  return user || User.EMPTY;
}
```

### Don't Pass Null:

- **Null arguments create confusion**
- **Use optional parameters or default values**

```typescript
// Bad - accepts null
function processUser(user: User | null): void {
  if (user === null) {
    return;
  }
  // process user
}

// Good - uses optional parameter
function processUser(user?: User): void {
  if (!user) {
    return;
  }
  // process user
}

// Better - provides default
function processUser(user: User = User.ANONYMOUS): void {
  // always process user
}
```

### The Bottom Line:

- **Use exceptions for error handling**
- **Write try-catch blocks first**
- **Provide meaningful error messages**
- **Avoid null returns and parameters**
- **Handle errors at the appropriate level**

## Chapter 8: Boundaries

### The Rule: Keep Third-Party Code at the Boundaries

- **Don't let third-party code leak into your application**
- **Wrap external APIs in your own interfaces**
- **This gives you control and makes testing easier**

### Using Third-Party Code:

**Bad Example (Direct Usage):**

```typescript
// Bad - third-party code scattered throughout
import { log4j } from "log4j";

class UserService {
  async createUser(userData: UserData): Promise<User> {
    try {
      const user = await this.repository.create(userData);
      log4j.info(`User created: ${user.id}`);
      return user;
    } catch (error) {
      log4j.error(`Failed to create user: ${error.message}`);
      throw error;
    }
  }
}
```

**Good Example (Wrapped in Interface):**

```typescript
// Good - wrapped in your own interface
interface Logger {
  info(message: string): void;
  error(message: string): void;
}

class Log4jLogger implements Logger {
  info(message: string): void {
    log4j.info(message);
  }

  error(message: string): void {
    log4j.error(message);
  }
}

class UserService {
  constructor(private logger: Logger) {}

  async createUser(userData: UserData): Promise<User> {
    try {
      const user = await this.repository.create(userData);
      this.logger.info(`User created: ${user.id}`);
      return user;
    } catch (error) {
      this.logger.error(`Failed to create user: ${error.message}`);
      throw error;
    }
  }
}
```

### Learning Tests:

- **Write tests to learn how third-party code works**
- **These tests serve as documentation**
- **They help you understand the API before using it**

```typescript
// Learning test for a third-party API
describe("ThirdPartyAPI Learning Tests", () => {
  it("should handle empty responses", () => {
    const api = new ThirdPartyAPI();
    const result = api.processData([]);
    expect(result).toEqual({ count: 0, items: [] });
  });

  it("should handle malformed data", () => {
    const api = new ThirdPartyAPI();
    expect(() => api.processData(null)).toThrow("Invalid input");
  });
});
```

### Using Code That Doesn't Exist Yet:

- **Use interfaces to define contracts**
- **Implement with stubs until real code is available**
- **This allows parallel development**

```typescript
// Define the interface first
interface PaymentGateway {
  processPayment(amount: number, cardNumber: string): Promise<PaymentResult>;
}

// Implement a stub for development
class StubPaymentGateway implements PaymentGateway {
  async processPayment(
    amount: number,
    cardNumber: string
  ): Promise<PaymentResult> {
    return {
      success: true,
      transactionId: "stub-" + Date.now(),
      amount: amount,
    };
  }
}

// Use the interface in your code
class OrderService {
  constructor(private paymentGateway: PaymentGateway) {}

  async processOrder(order: Order): Promise<OrderResult> {
    const payment = await this.paymentGateway.processPayment(
      order.total,
      order.cardNumber
    );

    if (payment.success) {
      return { status: "completed", paymentId: payment.transactionId };
    }

    return { status: "failed", reason: "Payment failed" };
  }
}
```

## Chapter 9: Unit Tests

### The Rule: Tests Are as Important as Production Code

- **Tests enable the -ilities (reliability, maintainability, etc.)**
- **Keep tests clean and readable**
- **Tests are documentation of how your code should work**

### The Three Laws of TDD:

1. **First Law**: You may not write production code until you have written a failing unit test
2. **Second Law**: You may not write more of a unit test than is sufficient to fail
3. **Third Law**: You may not write more production code than is sufficient to pass the currently failing test

### Keeping Tests Clean:

**Bad Example (Dirty Test):**

```typescript
// Bad - test is hard to read and understand
it("should work", () => {
  const user = new User(
    "john",
    "doe",
    "john@example.com",
    "123-45-6789",
    "123 Main St",
    "Anytown",
    "CA",
    "12345",
    "USA",
    "+1-555-123-4567",
    new Date("1990-01-01"),
    "MALE",
    "SINGLE",
    "ENGINEER",
    50000,
    "ACTIVE",
    new Date(),
    new Date()
  );
  const result = userService.processUser(user);
  expect(result.status).toBe("SUCCESS");
  expect(result.userId).toBeDefined();
  expect(result.timestamp).toBeDefined();
  expect(result.processedAt).toBeDefined();
});
```

**Good Example (Clean Test):**

```typescript
// Good - test is clear and focused
it("should successfully process a valid user", () => {
  const user = createValidUser();
  const result = userService.processUser(user);

  expect(result.status).toBe("SUCCESS");
  expect(result.userId).toBeDefined();
});

function createValidUser(): User {
  return {
    firstName: "John",
    lastName: "Doe",
    email: "john@example.com",
    // ... other required fields with sensible defaults
  };
}
```

### Tests Enable the -ilities:

- **Reliability**: Tests catch bugs before they reach production
- **Maintainability**: Tests give confidence when refactoring
- **Extensibility**: Tests document how to use your code
- **Documentation**: Tests show examples of your API

### Clean Tests Follow F.I.R.S.T.:

**Fast**: Tests should run quickly

```typescript
// Good - fast test
it("should calculate area of circle", () => {
  const circle = new Circle(5);
  expect(circle.area()).toBe(78.54);
});

// Bad - slow test
it("should process large file", async () => {
  const file = await readLargeFile("huge-file.csv"); // This takes time
  const result = await processFile(file);
  expect(result).toBeDefined();
});
```

**Independent**: Tests should not depend on each other

```typescript
// Good - independent tests
it("should create user", () => {
  const user = userService.createUser(validUserData);
  expect(user.id).toBeDefined();
});

it("should update user", () => {
  const user = userService.createUser(validUserData);
  const updated = userService.updateUser(user.id, { name: "Jane" });
  expect(updated.name).toBe("Jane");
});

// Bad - dependent tests
it("should create user", () => {
  globalUser = userService.createUser(validUserData);
  expect(globalUser.id).toBeDefined();
});

it("should update user", () => {
  // Depends on globalUser from previous test
  const updated = userService.updateUser(globalUser.id, { name: "Jane" });
  expect(updated.name).toBe("Jane");
});
```

**Repeatable**: Tests should work in any environment

```typescript
// Good - repeatable test
it("should calculate tax correctly", () => {
  const order = { items: [{ price: 100 }], taxRate: 0.08 };
  const tax = calculateTax(order);
  expect(tax).toBe(8);
});

// Bad - depends on external factors
it("should get current exchange rate", async () => {
  const rate = await exchangeRateService.getCurrentRate("USD", "EUR");
  expect(rate).toBeGreaterThan(0); // Rate changes constantly
});
```

**Self-Validating**: Tests should have a boolean output

```typescript
// Good - self-validating
it("should return valid user", () => {
  const user = userService.getUser("123");
  expect(user).toBeDefined();
  expect(user.id).toBe("123");
  expect(user.name).toBeDefined();
});

// Bad - requires manual inspection
it("should log user creation", () => {
  userService.createUser(validUserData);
  // How do you verify logging happened?
  // This test doesn't actually validate anything
});
```

**Timely**: Tests should be written just before production code

- Write tests first (TDD)
- Tests guide your design
- Tests document your intent

### The Bottom Line:

- **Tests are as important as production code**
- **Keep tests clean and readable**
- **Follow the F.I.R.S.T. principles**
- **Tests enable refactoring and maintenance**
- **Write tests before production code**

### Dart/Flutter Testing Best Practices:

- **Use `flutter_test` package for widget and integration tests**
- **Use `mockito` or `mocktail` for mocking dependencies**
- **Test both success and failure scenarios**
- **Use `group()` to organize related tests**
- **Use descriptive test names that explain the expected behavior**
- **Test edge cases and boundary conditions**
- **Use `setUp()` and `tearDown()` for test initialization and cleanup**

**Example Test Structure:**

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mockito/mockito.dart';

void main() {
  group('UserService', () {
    late UserService userService;
    late MockUserRepository mockRepository;

    setUp(() {
      mockRepository = MockUserRepository();
      userService = UserService(mockRepository);
    });

    group('createUser', () {
      test('should create user successfully', () async {
        // Arrange
        final userData = UserData(name: 'John', email: 'john@example.com');
        final expectedUser = User(id: '1', name: 'John', email: 'john@example.com');

        when(mockRepository.create(userData)).thenAnswer((_) async => expectedUser);

        // Act
        final result = await userService.createUser(userData);

        // Assert
        expect(result, equals(expectedUser));
        verify(mockRepository.create(userData)).called(1);
      });

      test('should throw exception when repository fails', () async {
        // Arrange
        final userData = UserData(name: 'John', email: 'john@example.com');
        when(mockRepository.create(userData)).thenThrow(Exception('Database error'));

        // Act & Assert
        expect(
          () => userService.createUser(userData),
          throwsA(isA<Exception>()),
        );
      });
    });
  });
}
```

## Chapter 10: Classes

### The Rule: Classes Should Be Small

- **Classes should have a single responsibility**
- **Classes should be cohesive**
- **Classes should be focused on one thing**

### Class Organization:

**The Single Responsibility Principle (SRP):**

- A class should have only one reason to change
- If a class has multiple responsibilities, it has multiple reasons to change
- This makes the class harder to maintain and test

**Bad Example (Multiple Responsibilities):**

```typescript
// Bad - class does too many things
class UserManager {
  // User management
  createUser(userData: UserData): User {
    /* ... */
  }
  updateUser(id: string, data: Partial<User>): User {
    /* ... */
  }
  deleteUser(id: string): void {
    /* ... */
  }

  // Authentication
  authenticateUser(email: string, password: string): boolean {
    /* ... */
  }
  resetPassword(email: string): void {
    /* ... */
  }

  // Email notifications
  sendWelcomeEmail(user: User): void {
    /* ... */
  }
  sendPasswordResetEmail(email: string): void {
    /* ... */
  }

  // Database operations
  saveToDatabase(user: User): void {
    /* ... */
  }
  loadFromDatabase(id: string): User {
    /* ... */
  }
}
```

**Good Example (Single Responsibility):**

```typescript
// Good - each class has one responsibility
class UserService {
  constructor(
    private userRepository: UserRepository,
    private authService: AuthService,
    private emailService: EmailService
  ) {}

  createUser(userData: UserData): User {
    const user = this.userRepository.create(userData);
    this.emailService.sendWelcomeEmail(user);
    return user;
  }

  updateUser(id: string, data: Partial<User>): User {
    return this.userRepository.update(id, data);
  }

  deleteUser(id: string): void {
    this.userRepository.delete(id);
  }
}

class AuthService {
  authenticateUser(email: string, password: string): boolean {
    /* ... */
  }
  resetPassword(email: string): void {
    /* ... */
  }
}

class EmailService {
  sendWelcomeEmail(user: User): void {
    /* ... */
  }
  sendPasswordResetEmail(email: string): void {
    /* ... */
  }
}
```

### Cohesion:

- **Classes should have high cohesion**
- **Methods should work together on the same data**
- **Low cohesion means the class is doing too many things**

**High Cohesion Example:**

```typescript
// Good - high cohesion
class Circle {
  private radius: number;
  private center: Point;

  constructor(radius: number, center: Point) {
    this.radius = radius;
    this.center = center;
  }

  // All methods work with radius and center
  area(): number {
    return Math.PI * this.radius * this.radius;
  }

  circumference(): number {
    return 2 * Math.PI * this.radius;
  }

  contains(point: Point): boolean {
    const distance = this.center.distanceTo(point);
    return distance <= this.radius;
  }

  scale(factor: number): void {
    this.radius *= factor;
  }
}
```

**Low Cohesion Example:**

```typescript
// Bad - low cohesion
class Utility {
  // These methods don't work together
  calculateCircleArea(radius: number): number {
    return Math.PI * radius * radius;
  }

  validateEmail(email: string): boolean {
    return email.includes("@");
  }

  formatCurrency(amount: number): string {
    return `$${amount.toFixed(2)}`;
  }

  generateRandomId(): string {
    return Math.random().toString(36).substr(2, 9);
  }
}
```

### Organizing for Change:

- **Classes should be open for extension, closed for modification**
- **Use interfaces and dependency injection**
- **This makes your code flexible and testable**

```typescript
// Good - organized for change
interface UserRepository {
  create(userData: UserData): User;
  findById(id: string): User | null;
  update(id: string, data: Partial<User>): User;
  delete(id: string): void;
}

class DatabaseUserRepository implements UserRepository {
  // Database-specific implementation
}

class InMemoryUserRepository implements UserRepository {
  // In-memory implementation for testing
}

class UserService {
  constructor(private userRepository: UserRepository) {}

  // Service doesn't know about specific implementations
}
```

## Chapter 11: Systems

### The Rule: Separate Construction from Use

- **Don't mix construction logic with business logic**
- **Use dependency injection to manage dependencies**
- **Keep your system architecture clean and flexible**

### How to Build a City:

- **You don't build a city all at once**
- **You build it incrementally, piece by piece**
- **Each piece has its own purpose and interface**

### Separate Construction from Use:

**Bad Example (Mixed Concerns):**

```typescript
// Bad - construction mixed with business logic
class OrderService {
  private database: Database;
  private emailService: EmailService;
  private paymentGateway: PaymentGateway;

  constructor() {
    // Construction logic mixed with business logic
    this.database = new Database("localhost", "orders", "user", "pass");
    this.emailService = new EmailService("smtp.gmail.com", "user", "pass");
    this.paymentGateway = new PaymentGateway("stripe", "sk_test_...");
  }

  async processOrder(order: Order): Promise<void> {
    // Business logic
    await this.database.save(order);
    await this.emailService.sendConfirmation(order);
    await this.paymentGateway.processPayment(order);
  }
}
```

**Good Example (Separated Concerns):**

```typescript
// Good - construction separated from use
class OrderService {
  constructor(
    private database: Database,
    private emailService: EmailService,
    private paymentGateway: PaymentGateway
  ) {}

  async processOrder(order: Order): Promise<void> {
    // Only business logic here
    await this.database.save(order);
    await this.emailService.sendConfirmation(order);
    await this.paymentGateway.processPayment(order);
  }
}

// Construction happens elsewhere
class OrderServiceFactory {
  static create(): OrderService {
    const database = new Database("localhost", "orders", "user", "pass");
    const emailService = new EmailService("smtp.gmail.com", "user", "pass");
    const paymentGateway = new PaymentGateway("stripe", "sk_test_...");

    return new OrderService(database, emailService, paymentGateway);
  }
}
```

### Dependency Injection:

- **Pass dependencies into your classes**
- **Don't create dependencies inside your classes**
- **This makes testing and flexibility easier**

```typescript
// Good - dependency injection
class UserService {
  constructor(
    private userRepository: UserRepository,
    private emailService: EmailService,
    private logger: Logger
  ) {}

  async createUser(userData: UserData): Promise<User> {
    try {
      const user = await this.userRepository.create(userData);
      await this.emailService.sendWelcomeEmail(user);
      this.logger.info(`User created: ${user.id}`);
      return user;
    } catch (error) {
      this.logger.error(`Failed to create user: ${error.message}`);
      throw error;
    }
  }
}

// Easy to test with mocks
const mockRepository = new MockUserRepository();
const mockEmailService = new MockEmailService();
const mockLogger = new MockLogger();

const userService = new UserService(
  mockRepository,
  mockEmailService,
  mockLogger
);
```

### Scaling Up:

- **Start simple and add complexity as needed**
- **Don't over-engineer from the beginning**
- **Use patterns that emerge naturally**

**Simple Start:**

```typescript
// Start simple
class SimpleUserService {
  async createUser(userData: UserData): Promise<User> {
    const user = await this.database.create(userData);
    return user;
  }
}
```

**Add Complexity as Needed:**

```typescript
// Add features incrementally
class UserService {
  constructor(
    private userRepository: UserRepository,
    private emailService: EmailService,
    private logger: Logger,
    private cache: Cache,
    private eventBus: EventBus
  ) {}

  async createUser(userData: UserData): Promise<User> {
    const user = await this.userRepository.create(userData);

    // Add features incrementally
    await this.emailService.sendWelcomeEmail(user);
    this.logger.info(`User created: ${user.id}`);
    await this.cache.set(`user:${user.id}`, user);
    await this.eventBus.publish("user.created", user);

    return user;
  }
}
```

### The Bottom Line:

- **Separate construction from use**
- **Use dependency injection**
- **Start simple and scale up**
- **Keep your architecture clean and flexible**
- **Don't over-engineer from the start**

## Chapter 12: Emergence

### The Rule: Simple Design Emerges from Following Simple Rules

- **Don't try to design everything upfront**
- **Follow simple rules and let good design emerge**
- **Refactor continuously to improve the design**

### The Four Rules of Simple Design:

**Rule 1: Runs All the Tests**

- Your code must pass all tests
- This ensures your code works correctly
- Tests give you confidence to refactor

**Rule 2: No Duplication**

- Don't repeat code
- Don't repeat knowledge
- Extract common functionality

**Rule 3: Expressive**

- Code should be self-documenting
- Names should reveal intent
- Code should read like a story

**Rule 4: Minimal Classes and Methods**

- Keep classes and methods small
- Remove unnecessary complexity
- Each piece should have a clear purpose

### How Emergent Design Works:

**Start Simple:**

```typescript
// Start with the simplest thing that could work
class UserService {
  async createUser(userData: UserData): Promise<User> {
    const user = await this.database.create(userData);
    return user;
  }
}
```

**Add Features Incrementally:**

```typescript
// Add validation when needed
class UserService {
  async createUser(userData: UserData): Promise<User> {
    this.validateUserData(userData);
    const user = await this.database.create(userData);
    return user;
  }

  private validateUserData(userData: UserData): void {
    if (!userData.email) {
      throw new Error("Email is required");
    }
  }
}
```

**Refactor to Remove Duplication:**

```typescript
// Extract common validation logic
class UserService {
  async createUser(userData: UserData): Promise<User> {
    this.validator.validate(userData);
    const user = await this.database.create(userData);
    return user;
  }

  async updateUser(id: string, userData: Partial<UserData>): Promise<User> {
    this.validator.validatePartial(userData);
    return await this.database.update(id, userData);
  }
}
```

**Let Patterns Emerge:**

```typescript
// Pattern emerges: validation + database operation
class UserService {
  constructor(
    private validator: UserValidator,
    private database: UserDatabase
  ) {}

  async createUser(userData: UserData): Promise<User> {
    this.validator.validate(userData);
    return await this.database.create(userData);
  }

  async updateUser(id: string, userData: Partial<UserData>): Promise<User> {
    this.validator.validatePartial(userData);
    return await this.database.update(id, userData);
  }

  async deleteUser(id: string): Promise<void> {
    return await this.database.delete(id);
  }
}
```

### The Bottom Line:

- **Follow the four rules of simple design**
- **Start simple and add complexity as needed**
- **Refactor continuously to improve design**
- **Let good patterns emerge naturally**
- **Don't over-design from the beginning**

## Chapter 13: Concurrency

### The Rule: Concurrency is Hard, Keep It Simple

- **Concurrency adds complexity**
- **Keep concurrent code separate from business logic**
- **Test concurrent code thoroughly**

### Why Concurrency is Hard:

- **Race conditions**: Multiple threads accessing shared data
- **Deadlocks**: Threads waiting for each other forever
- **Livelocks**: Threads actively avoiding each other
- **Resource contention**: Multiple threads competing for resources

### Concurrency Defense Principles:

**Single Responsibility Principle:**

- Keep concurrent code separate from business logic
- Each class should have one reason to change

```typescript
// Bad - business logic mixed with concurrency
class UserService {
  private users = new Map<string, User>();
  private lock = new Mutex();

  async updateUser(id: string, data: Partial<User>): Promise<User> {
    await this.lock.acquire();
    try {
      const user = this.users.get(id);
      if (!user) {
        throw new Error("User not found");
      }
      const updatedUser = { ...user, ...data };
      this.users.set(id, updatedUser);
      return updatedUser;
    } finally {
      this.lock.release();
    }
  }
}

// Good - separation of concerns
class UserService {
  constructor(private userRepository: UserRepository) {}

  async updateUser(id: string, data: Partial<User>): Promise<User> {
    return await this.userRepository.update(id, data);
  }
}

class ThreadSafeUserRepository implements UserRepository {
  private users = new Map<string, User>();
  private lock = new Mutex();

  async update(id: string, data: Partial<User>): Promise<User> {
    await this.lock.acquire();
    try {
      const user = this.users.get(id);
      if (!user) {
        throw new Error("User not found");
      }
      const updatedUser = { ...user, ...data };
      this.users.set(id, updatedUser);
      return updatedUser;
    } finally {
      this.lock.release();
    }
  }
}
```

**Limit the Scope of Data:**

- Keep shared data to a minimum
- Use copies of data when possible
- Pass data between threads instead of sharing

```typescript
// Bad - shared mutable state
class BadCounter {
  private count = 0;
  private lock = new Mutex();

  async increment(): Promise<number> {
    await this.lock.acquire();
    try {
      this.count++;
      return this.count;
    } finally {
      this.lock.release();
    }
  }
}

// Good - immutable data passed between threads
class GoodCounter {
  async increment(currentCount: number): Promise<number> {
    return currentCount + 1;
  }
}

// Usage
const counter = new GoodCounter();
const newCount = await counter.increment(currentCount);
```

**Use Thread-Safe Collections:**

- Use collections designed for concurrent access
- Don't try to make regular collections thread-safe

```typescript
// Bad - manually synchronized regular collection
class BadUserCache {
  private users = new Map<string, User>();
  private lock = new Mutex();

  async getUser(id: string): Promise<User | undefined> {
    await this.lock.acquire();
    try {
      return this.users.get(id);
    } finally {
      this.lock.release();
    }
  }

  async setUser(id: string, user: User): Promise<void> {
    await this.lock.acquire();
    try {
      this.users.set(id, user);
    } finally {
      this.lock.release();
    }
  }
}

// Good - use thread-safe collection
class GoodUserCache {
  private users = new Map<string, User>();

  getUser(id: string): User | undefined {
    return this.users.get(id);
  }

  setUser(id: string, user: User): void {
    this.users.set(id, user);
  }
}
```

### Testing Concurrent Code:

**Make Threaded Code Pluggable:**

```typescript
// Good - easy to test with different implementations
interface UserRepository {
  getUser(id: string): Promise<User>;
  setUser(id: string, user: User): Promise<void>;
}

class ThreadedUserService {
  constructor(private repository: UserRepository) {}

  async getUser(id: string): Promise<User> {
    return await this.repository.getUser(id);
  }
}

// Easy to test with mock
const mockRepository = new MockUserRepository();
const service = new ThreadedUserService(mockRepository);
```

**Make Threaded Code Tunable:**

```typescript
// Good - configurable for testing
class ConfigurableUserService {
  constructor(
    private repository: UserRepository,
    private threadCount: number = 4
  ) {}

  async processUsers(userIds: string[]): Promise<User[]> {
    const chunks = this.chunkArray(userIds, this.threadCount);
    const promises = chunks.map((chunk) => this.processChunk(chunk));
    const results = await Promise.all(promises);
    return results.flat();
  }

  private chunkArray<T>(array: T[], size: number): T[][] {
    const chunks: T[][] = [];
    for (let i = 0; i < array.length; i += size) {
      chunks.push(array.slice(i, i + size));
    }
    return chunks;
  }
}
```

### The Bottom Line:

- **Keep concurrent code simple and separate**
- **Use thread-safe collections and utilities**
- **Test concurrent code thoroughly**
- **Make concurrent code configurable and testable**
- **Remember: concurrency is hard, so keep it simple**

## Chapter 14: Smells and Heuristics

### The Rule: Trust Your Nose

- **Code smells are indicators of potential problems**
- **Heuristics are rules of thumb to guide you**
- **When you see a smell, investigate and fix it**

### Common Code Smells:

**Comments:**

- **Inappropriate Information**: Comments that don't belong in code
- **Obsolete Comment**: Comments that are no longer accurate
- **Redundant Comment**: Comments that just repeat the code
- **Poorly Written Comment**: Comments that are unclear or misleading
- **Commented-Out Code**: Dead code that confuses readers

**Functions:**

- **Too Many Arguments**: Functions with more than 3 parameters
- **Output Arguments**: Arguments that are modified by the function
- **Flag Arguments**: Boolean parameters that control function behavior
- **Dead Function**: Functions that are never called

**General:**

- **Multiple Languages**: Different languages in one source file
- **Obvious Behavior**: Missing implementation of expected behavior
- **Incorrect Behavior at Boundaries**: Edge cases not handled properly
- **Overridden Safeties**: Bypassing safety mechanisms
- **Duplication**: Repeated code or knowledge
- **Code at Wrong Level of Abstraction**: Mixed levels of detail

### Quick Heuristics:

**When You See:**

- **Long functions** → Break them into smaller ones
- **Large classes** → Split them into focused classes
- **Many parameters** → Use objects to group related data
- **Nested conditionals** → Extract methods or use early returns
- **Magic numbers** → Replace with named constants
- **Long import lists** → Check if you need all those dependencies

## Chapter 15: Putting It All Together

### The Rule: Practice Makes Perfect

- **Clean code is a skill that improves with practice**
- **Start with one rule and master it before moving to the next**
- **Refactor existing code to apply these principles**

### Daily Practice Routine:

**Morning Code Review:**

1. Look at yesterday's code
2. Identify one area to improve
3. Apply one clean code principle
4. Commit the improvement

**During Development:**

1. Write a test first (TDD)
2. Write the simplest code that passes
3. Refactor to improve design
4. Repeat

**End of Day:**

1. Review what you wrote
2. Identify one smell or improvement
3. Fix it before leaving
4. Leave the code cleaner than you found it

### Team Adoption:

**Start Small:**

1. Pick one rule for the team to focus on
2. Practice it for a week
3. Review and discuss improvements
4. Move to the next rule

**Code Reviews:**

1. Focus on the chosen rule
2. Give specific, actionable feedback
3. Celebrate improvements
4. Learn from each other

**Pair Programming:**

1. Work together on the same rule
2. Discuss design decisions
3. Share knowledge and techniques
4. Build team consensus

## Final Thoughts

### Remember Uncle Bob's Words:

> **"Writing clean code is what you must do in order to call yourself a professional. There is no reasonable excuse for doing anything less than your best."**

### The Journey to Clean Code:

- **It's not about perfection** - it's about continuous improvement
- **It's not about rules** - it's about developing good judgment
- **It's not about speed** - it's about sustainable development
- **It's not about you** - it's about the team and future developers

### Your Professional Responsibility:

- **Write code that others can understand**
- **Write code that you'll be proud of tomorrow**
- **Write code that makes the world a better place**
- **Write code that reflects your craftsmanship**

---

## Quick Reference Guide

### The Core Rules:

1. **Names**: Reveal intent, be clear, avoid disinformation
2. **Functions**: Small, do one thing, few arguments
3. **Comments**: Explain why, not what; avoid when possible
4. **Formatting**: Consistent, readable, communicative
5. **Objects**: Hide data, expose behavior
6. **Error Handling**: Use exceptions, provide context
7. **Boundaries**: Keep third-party code at the edges
8. **Tests**: Clean, fast, independent, repeatable
9. **Classes**: Small, single responsibility, cohesive
10. **Systems**: Separate construction from use
11. **Emergence**: Follow simple rules, let design emerge
12. **Concurrency**: Keep it simple, separate concerns

### Dart/Flutter Specific Rules:

13. **Widgets**: Keep them small, focused, and reusable
14. **State Management**: Separate business logic from UI
15. **Null Safety**: Use Dart's null safety features effectively
16. **Async Operations**: Handle futures and streams properly
17. **Testing**: Use Flutter's testing framework effectively
18. **Performance**: Use `const` constructors and avoid unnecessary rebuilds

### The Boy Scout Rule:

**"Leave the campground cleaner than you found it."**

### The Four Rules of Simple Design:

1. **Runs all the tests**
2. **No duplication**
3. **Expressive**
4. **Minimal classes and methods**

---

## Flutter-Specific Clean Code Practices

### Widget Organization:

- **Keep widgets small and focused on a single responsibility**
- **Extract reusable widgets into separate classes**
- **Use `const` constructors for widgets that don't change**
- **Prefer composition over inheritance for widget relationships**

**Good Example:**

```dart
// Good - focused, reusable widget
class UserAvatar extends StatelessWidget {
  final String imageUrl;
  final double size;
  final VoidCallback? onTap;

  const UserAvatar({
    super.key,
    required this.imageUrl,
    this.size = 40.0,
    this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: onTap,
      child: CircleAvatar(
        radius: size / 2,
        backgroundImage: NetworkImage(imageUrl),
      ),
    );
  }
}
```

**Bad Example:**

```dart
// Bad - widget does too many things
class UserProfileCard extends StatelessWidget {
  final User user;

  const UserProfileCard({super.key, required this.user});

  @override
  Widget build(BuildContext context) {
    return Card(
      child: Column(
        children: [
          // User info
          ListTile(
            leading: CircleAvatar(
              backgroundImage: NetworkImage(user.avatarUrl),
            ),
            title: Text(user.name),
            subtitle: Text(user.email),
          ),
          // Actions
          ButtonBar(
            children: [
              TextButton(
                onPressed: () => _editUser(context),
                child: const Text('Edit'),
              ),
              TextButton(
                onPressed: () => _deleteUser(context),
                child: const Text('Delete'),
              ),
            ],
          ),
          // Statistics
          Padding(
            padding: const EdgeInsets.all(16.0),
            child: Row(
              mainAxisAlignment: MainAxisAlignment.spaceAround,
              children: [
                _buildStat('Posts', user.postCount),
                _buildStat('Followers', user.followerCount),
                _buildStat('Following', user.followingCount),
              ],
            ),
          ),
        ],
      ),
    );
  }

  Widget _buildStat(String label, int count) {
    return Column(
      children: [
        Text(
          count.toString(),
          style: Theme.of(context).textTheme.headlineSmall,
        ),
        Text(label),
      ],
    );
  }

  void _editUser(BuildContext context) {
    // Navigation logic
  }

  void _deleteUser(BuildContext context) {
    // Delete logic
  }
}
```

### State Management:

- **Keep business logic separate from UI code**
- **Use appropriate state management solutions (Provider, Riverpod, Bloc, etc.)**
- **Don't put business logic in widgets**
- **Use repositories and services for data operations**

### Error Handling in Flutter:

- **Use `FutureBuilder` and `StreamBuilder` with proper error handling**
- **Show user-friendly error messages**
- **Implement retry mechanisms when appropriate**
- **Use `try-catch` blocks in async operations**

---

_These rules are based on "Clean Code: A Handbook of Agile Software Craftsmanship" by Robert C. Martin (Uncle Bob)._

**Remember: Clean code is not a destination, it's a journey. Start today, practice daily, and never stop improving your craft.**
