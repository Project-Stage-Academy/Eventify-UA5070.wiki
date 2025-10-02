## Task 1 — Numericality Validation

```ruby
class Product < ApplicationRecord
  validates :price, numericality: { greater_than: 0 }
end

p = Product.new(price: 0)
puts p.valid?
````

**Question:** What will this output and why?

---

## Task 2 — Rubocop Method Length

`.rubocop.yml`:

```yaml
Metrics/MethodLength:
  Max: 5
```

```ruby
def long_method
  puts "line 1"
  puts "line 2"
  puts "line 3"
  puts "line 4"
  puts "line 5"
  puts "line 6"
end
```

**Question:** What warning will Rubocop report?

---

## Task 3 — Failing RSpec Test

```ruby
RSpec.describe "Math" do
  it "adds numbers" do
    expect(2 + 2).to eq(5)
  end
end
```

**Question:** Why will this test fail and what will RSpec output?

---

## Task 4 — Custom Validation

```ruby
class Event < ApplicationRecord
  validate :title_cannot_contain_forbidden_words

  private

  def title_cannot_contain_forbidden_words
    if title&.include?("Free")
      errors.add(:title, "cannot include word Free")
    end
  end
end

e = Event.new(title: "Free Pizza Party")
puts e.valid?
```

**Question:** What will this output and why?

---

## Task 5 — Rubocop Auto-correct

Code before:

```ruby
def hello(); puts "Hi" end
```

Rubocop command:

```bash
rubocop --auto-correct
```

**Question:** How will Rubocop rewrite this method?

---

## Task 6 — RSpec let vs Variable

```ruby
RSpec.describe User do
  user = User.new(email: "test@example.com")

  let(:lazy_user) { User.new(email: "lazy@example.com") }

  it "checks user" do
    puts user.email
    puts lazy_user.email
  end
end
```

**Question:** When is `user` created and when is `lazy_user` created?

---

## Task 7 — before Hook Reset

```ruby
RSpec.describe "Counter" do
  before do
    @num = 0
  end

  it "increments" do
    @num += 1
    puts @num
  end

  it "increments again" do
    @num += 1
    puts @num
  end
end
```

**Question:** What values will be printed in each test?

---

## Task 8 — Uniqueness Testing Strategy

```ruby
it "validates uniqueness" do
  User.create!(email: "a@example.com")
  duplicate = User.new(email: "a@example.com")
  expect(duplicate.valid?).to eq(false)
end
```

**Question:** Why might using `shoulda-matchers` be preferred over manually testing uniqueness like this?

---

## Task 9 — Presence Validation with Nil and Blank

```ruby
class User < ApplicationRecord
  validates :email, presence: true
end

u1 = User.new(email: nil)
u2 = User.new(email: "")
puts u1.valid?
puts u2.valid?
```

**Question:** What will each output and why?

---

## Task 10 — Rubocop Single vs Double Quotes

`.rubocop.yml`:

```yaml
Style/StringLiterals:
  EnforcedStyle: double_quotes
```

```ruby
puts 'Hello'
```

**Question:** What warning will Rubocop show?

---

## Task 11 — RSpec Expect vs Allow

```ruby
class Greeter
  def hello
    "Hello"
  end
end

RSpec.describe Greeter do
  it "mocks method" do
    greeter = Greeter.new
    allow(greeter).to receive(:hello).and_return("Hi")
    puts greeter.hello
  end
end
```

**Question:** What will this print and why?

---

## Task 12 — Validation Order of Execution

```ruby
class User < ApplicationRecord
  validates :email, presence: true
  validate :custom_check

  def custom_check
    puts "Custom validation called"
  end
end

u = User.new(email: nil)
u.valid?
```

**Question:** Will `"Custom validation called"` be printed, and why?

---

## Task 13 — RSpec `change` Matcher

```ruby
RSpec.describe "Counter" do
  it "increments" do
    count = 0
    expect { count += 1 }.to change { count }.from(0).to(1)
  end
end
```

**Question:** Will this test pass or fail?

---