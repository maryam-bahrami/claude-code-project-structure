# Testing Patterns Skill

<!--
  This is a SKILL file that provides domain knowledge about testing best practices.
  
  Skills are automatically loaded by Claude Code when relevant to the task.
  This skill is loaded when writing, reviewing, or discussing tests.
-->

## Skill Metadata

**Name**: Testing Patterns  
**Domain**: Software Testing and Quality Assurance  
**Version**: 1.0  
**Last Updated**: 2026-06-03

---

## When to Use This Skill

This skill should be applied when:

- Writing new tests (unit, integration, or e2e)
- Reviewing test code
- Debugging failing tests
- Discussing test coverage or quality
- Planning test strategy
- User explicitly mentions testing

**Do NOT apply** when:
- Just reading non-test code
- Making minor non-test changes
- User explicitly says to skip tests

---

## Core Testing Principles

### 1. Test Behavior, Not Implementation

**Good** - Tests behavior:
```javascript
test('user can login with valid credentials', () => {
  login('user@example.com', 'password123');
  expect(dashboardIsVisible()).toBe(true);
});
```

**Bad** - Tests implementation details:
```javascript
test('login calls authenticateUser method', () => {
  const spy = jest.spyOn(auth, 'authenticateUser');
  login('user@example.com', 'password123');
  expect(spy).toHaveBeenCalled();
});
```

**Why**: Implementation can change without behavior changing. Testing behavior keeps tests stable and valuable.

---

### 2. Arrange-Act-Assert (AAA) Pattern

Structure tests in three clear sections:

```javascript
test('shopping cart calculates total correctly', () => {
  // Arrange - Set up test data and state
  const cart = new ShoppingCart();
  cart.addItem({ name: 'Book', price: 10 });
  cart.addItem({ name: 'Pen', price: 2 });
  
  // Act - Perform the action being tested
  const total = cart.calculateTotal();
  
  // Assert - Verify the expected outcome
  expect(total).toBe(12);
});
```

**Benefits**:
- Tests are easier to read and understand
- Clear separation of setup, action, and verification
- Easier to debug when tests fail

---

### 3. One Logical Assertion Per Test

**Good** - Focused tests:
```javascript
test('user can add item to cart', () => {
  cart.addItem(item);
  expect(cart.items).toHaveLength(1);
});

test('cart total updates when item added', () => {
  cart.addItem(item);
  expect(cart.total).toBe(10);
});
```

**Bad** - Multiple unrelated assertions:
```javascript
test('cart functionality', () => {
  cart.addItem(item);
  expect(cart.items).toHaveLength(1);
  expect(cart.total).toBe(10);
  expect(cart.isEmpty()).toBe(false);
  expect(user.notifications).toHaveLength(1);
});
```

**Why**: If one assertion fails, others don't run. Hard to identify what exactly broke.

**Exception**: Multiple related assertions for the same behavior are fine:
```javascript
test('user profile has all required fields', () => {
  const profile = getUserProfile(123);
  expect(profile.name).toBe('John');
  expect(profile.email).toBe('john@example.com');
  expect(profile.id).toBe(123);
});
```

---

## Unit Testing Patterns

### 1. Test Pure Functions Simply

Pure functions (same input → same output, no side effects) are easiest to test:

```javascript
// Pure function
function calculateDiscount(price, discountPercent) {
  return price * (discountPercent / 100);
}

// Simple test
test('calculates 10% discount correctly', () => {
  expect(calculateDiscount(100, 10)).toBe(10);
});
```

### 2. Isolate External Dependencies

Use dependency injection to make testing easier:

**Good** - Dependencies injected:
```javascript
class UserService {
  constructor(database, emailService) {
    this.db = database;
    this.email = emailService;
  }
  
  async createUser(userData) {
    const user = await this.db.insert(userData);
    await this.email.sendWelcome(user);
    return user;
  }
}

// Test with mocks
test('createUser sends welcome email', async () => {
  const mockDb = { insert: jest.fn().mockResolvedValue(testUser) };
  const mockEmail = { sendWelcome: jest.fn() };
  const service = new UserService(mockDb, mockEmail);
  
  await service.createUser({ name: 'John' });
  
  expect(mockEmail.sendWelcome).toHaveBeenCalledWith(testUser);
});
```

**Bad** - Hard-coded dependencies:
```javascript
class UserService {
  async createUser(userData) {
    const user = await Database.insert(userData); // Hard to mock
    await EmailService.sendWelcome(user); // Hard to mock
    return user;
  }
}
```

### 3. Test Edge Cases

Always test:
- **Boundary values**: 0, 1, max, min, negative
- **Empty inputs**: null, undefined, empty string, empty array
- **Invalid inputs**: wrong type, malformed data
- **Unexpected conditions**: network errors, timeouts, race conditions

```javascript
describe('calculateDiscount', () => {
  test('handles 0% discount', () => {
    expect(calculateDiscount(100, 0)).toBe(0);
  });
  
  test('handles 100% discount', () => {
    expect(calculateDiscount(100, 100)).toBe(100);
  });
  
  test('handles negative discount (no discount)', () => {
    expect(calculateDiscount(100, -10)).toBe(0);
  });
  
  test('handles discount > 100%', () => {
    expect(calculateDiscount(100, 150)).toBe(100); // Capped at price
  });
  
  test('handles zero price', () => {
    expect(calculateDiscount(0, 10)).toBe(0);
  });
});
```

---

## Mocking Guidelines

### When to Mock

**Mock external services**:
- API calls
- Database queries
- File system operations
- External libraries with side effects
- Time-dependent functions (Date.now)
- Random functions (Math.random)

**Don't mock internal logic**:
- Business logic
- Utility functions
- Data transformations
- Most of your own code

### Mocking Patterns

#### 1. Mock Return Values

```javascript
test('getUserData fetches from API', async () => {
  const mockFetch = jest.fn().mockResolvedValue({
    json: () => ({ id: 1, name: 'John' })
  });
  
  global.fetch = mockFetch;
  
  const user = await getUserData(1);
  
  expect(user.name).toBe('John');
  expect(mockFetch).toHaveBeenCalledWith('/api/users/1');
});
```

#### 2. Mock Implementations

```javascript
test('processPayment handles payment gateway errors', async () => {
  const mockGateway = {
    charge: jest.fn().mockRejectedValue(new Error('Card declined'))
  };
  
  await expect(processPayment(mockGateway, 100))
    .rejects
    .toThrow('Card declined');
});
```

#### 3. Spy on Real Objects

```javascript
test('logger records error message', () => {
  const loggerSpy = jest.spyOn(logger, 'error');
  
  processFailedRequest();
  
  expect(loggerSpy).toHaveBeenCalledWith(
    expect.stringContaining('Request failed')
  );
  
  loggerSpy.mockRestore();
});
```

### Anti-Patterns: When NOT to Mock

**❌ Don't mock everything**:
```javascript
// Over-mocked test - not testing anything real
test('user service works', () => {
  const mockDb = { query: jest.fn().mockResolvedValue([]) };
  const mockValidator = { validate: jest.fn().mockReturnValue(true) };
  const mockLogger = { log: jest.fn() };
  const mockCache = { get: jest.fn(), set: jest.fn() };
  
  // Test tells you nothing about actual behavior
});
```

**✅ Use real objects when possible**:
```javascript
test('user service validates and saves user', async () => {
  const inMemoryDb = new InMemoryDatabase(); // Real, lightweight DB
  const service = new UserService(inMemoryDb);
  
  await service.createUser({ name: 'John', email: 'john@example.com' });
  
  const users = await inMemoryDb.query('SELECT * FROM users');
  expect(users).toHaveLength(1);
  expect(users[0].name).toBe('John');
});
```

---

## Integration Testing Patterns

Integration tests verify multiple components work together correctly.

### 1. Test Real Interactions

```javascript
test('user registration flow', async () => {
  const app = createTestApp(); // Real app with test database
  
  const response = await request(app)
    .post('/register')
    .send({
      email: 'test@example.com',
      password: 'secure123',
      name: 'Test User'
    });
  
  expect(response.status).toBe(201);
  
  // Verify user was created in database
  const user = await db.query('SELECT * FROM users WHERE email = ?', 
    ['test@example.com']);
  expect(user).toBeDefined();
  
  // Verify welcome email was sent
  const emails = await emailTestQueue.getAll();
  expect(emails).toHaveLength(1);
  expect(emails[0].to).toBe('test@example.com');
});
```

### 2. Use Test Databases

**Good practices**:
- Use separate test database
- Reset database between tests
- Use transactions that roll back
- Or use in-memory database for speed

```javascript
beforeEach(async () => {
  await db.migrate.latest(); // Run migrations
  await db.seed.run(); // Seed test data
});

afterEach(async () => {
  await db.migrate.rollback(); // Clean up
});
```

### 3. Test Critical Paths End-to-End

Focus integration tests on:
- User authentication flows
- Payment processing
- Data persistence
- External service integrations
- API endpoints

---

## Test Naming Conventions

### Good Test Names

Test names should be descriptive and specify:
1. What is being tested
2. Under what conditions
3. What the expected outcome is

**Format**: `[unit] [should/can/does] [expected behavior] [when/with/if condition]`

```javascript
// ✅ Good test names
test('user can login with valid credentials')
test('shopping cart calculates total with multiple items')
test('email validation rejects invalid formats')
test('API returns 404 when user not found')
test('payment processes successfully with valid card')
test('cache returns stale data when expired')

// ❌ Bad test names
test('test login')
test('it works')
test('should pass')
test('test1')
test('user test')
```

### Describe Blocks for Organization

```javascript
describe('ShoppingCart', () => {
  describe('addItem', () => {
    test('adds item to cart when valid');
    test('throws error when item is null');
    test('updates quantity when item already exists');
  });
  
  describe('calculateTotal', () => {
    test('sums all item prices');
    test('applies discount when eligible');
    test('returns zero for empty cart');
  });
});
```

---

## Test Coverage Guidelines

### What to Aim For

- **80%+ code coverage** is a good target
- **100% coverage of critical paths**: auth, payments, data integrity
- **Coverage is necessary but not sufficient**: Quality > Quantity

### Coverage Metrics

```bash
# Generate coverage report
npm test -- --coverage

# View coverage
open coverage/lcov-report/index.html
```

Focus on:
- **Line coverage**: Which lines were executed
- **Branch coverage**: Which if/else paths were taken
- **Function coverage**: Which functions were called

### Don't Game Coverage

**❌ Bad**: Tests that just execute code without assertions
```javascript
test('runs without error', () => {
  calculateTotal(); // No assertions, just runs code
});
```

**✅ Good**: Tests that verify behavior
```javascript
test('calculateTotal returns correct sum', () => {
  const total = calculateTotal([10, 20, 30]);
  expect(total).toBe(60);
});
```

---

## Common Testing Anti-Patterns

### 1. ❌ Testing Implementation Details

```javascript
// Bad - breaks when refactoring
test('uses bubble sort algorithm', () => {
  const spy = jest.spyOn(sorter, 'bubbleSort');
  sorter.sort([3, 1, 2]);
  expect(spy).toHaveBeenCalled();
});

// Good - tests outcome
test('sorts array in ascending order', () => {
  expect(sorter.sort([3, 1, 2])).toEqual([1, 2, 3]);
});
```

### 2. ❌ Tests That Depend on Other Tests

```javascript
// Bad - tests affect each other
let user;
test('creates user', () => {
  user = createUser('John');
});
test('user can login', () => {
  login(user); // Depends on previous test
});

// Good - independent tests
test('creates user', () => {
  const user = createUser('John');
  expect(user.name).toBe('John');
});
test('user can login', () => {
  const user = createUser('Jane');
  login(user);
  expect(isLoggedIn()).toBe(true);
});
```

### 3. ❌ Unclear Test Failures

```javascript
// Bad - unclear what failed
test('user data is correct', () => {
  expect(data).toBeTruthy();
});

// Good - clear assertions
test('user data includes required fields', () => {
  expect(data.name).toBe('John');
  expect(data.email).toBe('john@example.com');
  expect(data.id).toBeGreaterThan(0);
});
```

### 4. ❌ Slow Tests

```javascript
// Bad - unnecessary delays
test('button click works', async () => {
  await sleep(5000); // Why wait?
  click(button);
});

// Good - fast tests
test('button click works', () => {
  click(button);
  expect(onClickHandler).toHaveBeenCalled();
});
```

### 5. ❌ Flaky Tests

Tests that sometimes pass, sometimes fail:

**Common causes**:
- Timing issues / race conditions
- Shared mutable state between tests
- Depending on external services
- Network requests
- Random data

**Solutions**:
- Use deterministic test data
- Mock external dependencies
- Properly clean up after tests
- Avoid setTimeout/setInterval in tests
- Use test utilities like `waitFor` for async operations

---

## Test Organization

### File Structure

```
src/
├── components/
│   ├── Button.jsx
│   └── Button.test.jsx          # Co-locate tests with code
│
tests/
├── unit/                         # Or separate test directory
├── integration/
└── e2e/
```

### Group Related Tests

```javascript
describe('User Authentication', () => {
  describe('Login', () => {
    test('succeeds with valid credentials');
    test('fails with invalid password');
    test('fails with non-existent user');
    test('locks account after 5 failed attempts');
  });
  
  describe('Logout', () => {
    test('clears session');
    test('redirects to login page');
  });
  
  describe('Password Reset', () => {
    test('sends reset email');
    test('validates reset token');
    test('updates password');
  });
});
```

---

## Framework-Specific Patterns

### React Testing Library

**Test what users see and do**:

```javascript
test('shows validation error for empty email', () => {
  const { getByLabelText, getByText, getByRole } = render(<LoginForm />);
  
  const emailInput = getByLabelText(/email/i);
  const submitButton = getByRole('button', { name: /login/i });
  
  fireEvent.change(emailInput, { target: { value: '' } });
  fireEvent.click(submitButton);
  
  expect(getByText(/email is required/i)).toBeInTheDocument();
});
```

### Jest Patterns

```javascript
// Setup and teardown
beforeAll(() => {
  // Runs once before all tests
});

beforeEach(() => {
  // Runs before each test
});

afterEach(() => {
  // Runs after each test
});

afterAll(() => {
  // Runs once after all tests
});

// Useful matchers
expect(value).toBe(expected);                    // Strict equality
expect(value).toEqual(expected);                 // Deep equality
expect(array).toContain(item);                   // Array/string contains
expect(fn).toThrow(error);                       // Function throws
expect(promise).resolves.toBe(value);            // Promise resolves
expect(mock).toHaveBeenCalledWith(...args);      // Mock was called
```

---

## When Writing Tests with Claude

When you're helping write or review tests:

1. **Ask for context** if test requirements aren't clear
2. **Follow AAA pattern** in all tests
3. **Write descriptive test names** that explain the scenario
4. **Test behavior, not implementation** details
5. **Include edge cases** automatically (null, empty, boundaries)
6. **Keep tests focused** - one logical assertion per test
7. **Avoid over-mocking** - use real objects when practical
8. **Make tests readable** - prefer clarity over cleverness
9. **Check coverage** - ensure critical paths are tested
10. **Run tests** after writing them to verify they work

---

## Applying This Skill

**When writing new code**:
- Suggest writing tests alongside the code
- Point out edge cases that need test coverage
- Recommend test structure and patterns

**When reviewing code**:
- Check if tests follow these patterns
- Identify missing test cases
- Suggest improvements to test quality
- Flag anti-patterns

**When debugging tests**:
- Help identify why tests are failing
- Suggest fixes that maintain test quality
- Recommend refactoring flaky tests

---

## Remember

> "Testing shows the presence, not the absence of bugs." - Edsger Dijkstra

**Good tests**:
- Give confidence that code works
- Catch bugs before production
- Document expected behavior
- Enable safe refactoring
- Are fast and reliable

**Tests are code too**: Write them with the same care and quality as production code.

---

*This skill helps maintain high-quality, reliable tests throughout the codebase.*
