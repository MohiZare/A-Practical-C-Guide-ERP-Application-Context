# OOP Deep Concepts, SOLID Principles & Design Patterns
### A Practical C# Guide — ERP Application Context
> Learn by analogy. Understand by contrast. Master by practice.

---

## 📚 Table of Contents

### Part 1 — OOP Deep Concepts
1. [Classes & Objects — The Blueprint vs The Building](#1-classes--objects)
2. [Encapsulation — The Bank Vault](#2-encapsulation)
3. [Abstraction — The Car Dashboard](#3-abstraction)
4. [Inheritance — The Employee Hierarchy](#4-inheritance)
5. [Polymorphism — The Universal Remote](#5-polymorphism)
6. [Interfaces vs Abstract Classes — The Contract vs The Template](#6-interfaces-vs-abstract-classes)
7. [Composition over Inheritance — Building with Lego](#7-composition-over-inheritance)
8. [Static vs Instance — The Factory vs The Product](#8-static-vs-instance)
9. [Value Types vs Reference Types — Twins vs Address Card](#9-value-types-vs-reference-types)
10. [Sealed, Virtual, Override, New — The Keyword Quartet](#10-sealed-virtual-override-new)

### Part 2 — SOLID Principles
11. [S — Single Responsibility](#11-s--single-responsibility)
12. [O — Open/Closed](#12-o--openclosed)
13. [L — Liskov Substitution](#13-l--liskov-substitution)
14. [I — Interface Segregation](#14-i--interface-segregation)
15. [D — Dependency Inversion](#15-d--dependency-inversion)

### Part 3 — Design Patterns
16. [Repository Pattern](#16-repository-pattern)
17. [Unit of Work Pattern](#17-unit-of-work-pattern)
18. [Factory Pattern](#18-factory-pattern)
19. [Strategy Pattern](#19-strategy-pattern)
20. [Observer Pattern](#20-observer-pattern)
21. [Decorator Pattern](#21-decorator-pattern)
22. [Builder Pattern](#22-builder-pattern)
23. [Singleton Pattern](#23-singleton-pattern)

### Part 4 — The Big Picture
24. [How It All Connects in Program.cs & ERP](#24-how-it-all-connects)

---

# PART 1 — OOP DEEP CONCEPTS

---

## 1. Classes & Objects

### The Analogy
A **class** is an architectural blueprint. An **object** is the actual building constructed from that blueprint. You can build many buildings from one blueprint — each is independent.

### The ERP Connection
In an ERP, an `Invoice` class describes what every invoice looks like. Each actual invoice (Invoice #1001, #1002) is a separate object in memory.

```csharp
// ❌ BAD — everything crammed together, no structure
// Just using variables floating around
string customerName = "Acme Corp";
decimal totalAmount = 5000m;
DateTime invoiceDate = DateTime.Now;
// What if you have 1000 invoices? Chaos.

// ✅ GOOD — a blueprint (class) that can produce many objects
public class Invoice
{
    // Fields — internal data storage
    private int _id;

    // Properties — controlled access to data
    public int Id
    {
        get => _id;
        private set
        {
            if (value <= 0)
                throw new ArgumentException("Invoice ID must be positive.");
            _id = value;
        }
    }

    public string CustomerName { get; set; } = string.Empty;
    public decimal TotalAmount { get; private set; }
    public DateTime InvoiceDate { get; private set; }
    public List<InvoiceItem> Items { get; private set; } = new();

    // Constructor — the "birth" of an object
    public Invoice(int id, string customerName)
    {
        Id = id;
        CustomerName = customerName;
        InvoiceDate = DateTime.UtcNow;
    }

    // Method — behavior the object knows how to do
    public void AddItem(InvoiceItem item)
    {
        Items.Add(item);
        RecalculateTotal();
    }

    private void RecalculateTotal()
    {
        TotalAmount = Items.Sum(i => i.Quantity * i.UnitPrice);
    }
}

// Creating objects from the blueprint
var invoice1 = new Invoice(1001, "Acme Corp");
var invoice2 = new Invoice(1002, "GlobalTech");
// Each is completely independent in memory
```

### 🔑 Key Points
- A class defines **what** an object is (structure) and **what it can do** (behavior)
- Each object has its **own copy** of instance data
- Constructors ensure an object is **valid from birth** — never create an object in an inconsistent state

---

## 2. Encapsulation

### The Analogy
Think of an ATM (Bank machine). You interact with it through buttons and a screen. You **cannot** reach inside and change the bank balance directly. The internal mechanics are **hidden and protected**. You can only do what the machine allows.

### The Core Idea
Encapsulation = **hiding internal state** + **exposing controlled access**. This protects your object from being put into an invalid state by outside code.

```csharp
// ❌ BAD — everything is public, anyone can set anything
public class Employee
{
    public string Name;           // Public field — anyone can write anything
    public decimal Salary;        // Anyone can set this to -99999
    public int VacationDays;      // No validation possible
}

// Somewhere in your ERP codebase (a bug or hack):
var emp = new Employee();
emp.Salary = -50000;    // VALID according to the compiler. Disaster.
emp.VacationDays = 999; // Also valid. Also a disaster.

// ✅ GOOD — encapsulation protects the object
public class Employee
{
    // Private backing fields
    private decimal _salary;
    private int _vacationDays;
    private readonly List<string> _auditLog = new();

    public string Name { get; private set; }
    public string Department { get; private set; }

    // Controlled property — validation built in
    public decimal Salary
    {
        get => _salary;
        private set  // Only this class can set salary
        {
            if (value < 0)
                throw new ArgumentException("Salary cannot be negative.");
            _salary = value;
        }
    }

    public int VacationDays
    {
        get => _vacationDays;
        private set
        {
            if (value < 0 || value > 30)
                throw new ArgumentOutOfRangeException("Vacation days must be 0–30.");
            _vacationDays = value;
        }
    }

    public IReadOnlyList<string> AuditLog => _auditLog.AsReadOnly();

    public Employee(string name, string department, decimal startingSalary)
    {
        Name = name;
        Department = department;
        Salary = startingSalary; // Goes through validation
        VacationDays = 15;       // Default
    }

    // Behavior methods — the ONLY way to change salary
    public void GiveRaise(decimal amount, string approvedBy)
    {
        if (amount <= 0)
            throw new ArgumentException("Raise must be positive.");

        var oldSalary = Salary;
        Salary += amount;
        _auditLog.Add($"Salary changed from {oldSalary:C} to {Salary:C} — approved by {approvedBy}");
    }

    public void TakeVacation(int days)
    {
        if (days > VacationDays)
            throw new InvalidOperationException($"Not enough vacation days. Available: {VacationDays}");
        VacationDays -= days;
    }
}

// Usage — clean, safe, auditable
var emp = new Employee("Sara Ahmed", "Finance", 60000m);
emp.GiveRaise(5000m, "HR Manager");
emp.TakeVacation(3);

// emp.Salary = -99999;  ← COMPILER ERROR. Impossible to corrupt the object.
```

### 🔑 Key Points
- Make fields `private`, expose only what's needed
- Use `private set` or `init` on properties when external mutation is dangerous
- Expose behavior (methods) rather than raw data
- The object is responsible for **keeping itself valid**

---

## 3. Abstraction

### The Analogy
When you drive a car, you use the steering wheel, accelerator, and brakes. You don't need to know how the engine combustion works, how the gearbox transfers torque, or how ABS calculates brake pressure. The **complexity is hidden behind a simple interface**. That's abstraction.

### The Core Idea
Abstraction = showing **what** something does, hiding **how** it does it.

```csharp
// ❌ BAD — callers must know all the internal details
public class ReportGenerator
{
    public void GenerateReport(
        string connectionString,
        string sqlQuery,
        bool useCompression,
        int bufferSize,
        string fontFamily,
        float fontSize,
        bool embedFonts,
        string outputPath)
    {
        // 200 lines of internal complexity...
        // Every caller has to know all these details
    }
}

// ✅ GOOD — abstraction hides complexity behind a simple interface

// What the outside world sees — simple and clean
public interface IReportService
{
    Task<Report> GenerateAsync(ReportRequest request);
}

// The simple request object hides the complexity
public class ReportRequest
{
    public string ReportType { get; init; } = string.Empty;
    public DateRange Period { get; init; } = DateRange.ThisMonth;
    public string Department { get; init; } = string.Empty;
    public ReportFormat Format { get; init; } = ReportFormat.Pdf;
}

// The implementation — ALL the complexity lives here, not in callers
public class FinancialReportService : IReportService
{
    private readonly IDbConnection _db;
    private readonly IReportRenderer _renderer;
    private readonly IReportCache _cache;

    public FinancialReportService(IDbConnection db, IReportRenderer renderer, IReportCache cache)
    {
        _db = db;
        _renderer = renderer;
        _cache = cache;
    }

    public async Task<Report> GenerateAsync(ReportRequest request)
    {
        // All complexity here — the caller doesn't see any of this
        var cacheKey = BuildCacheKey(request);
        if (await _cache.ExistsAsync(cacheKey))
            return await _cache.GetAsync(cacheKey);

        var data = await FetchDataAsync(request);
        var formatted = FormatData(data, request.Period);
        var report = await _renderer.RenderAsync(formatted, request.Format);
        await _cache.SetAsync(cacheKey, report);
        return report;
    }

    // Private methods — the hidden "how"
    private string BuildCacheKey(ReportRequest r) => $"{r.ReportType}_{r.Department}_{r.Period}";
    private async Task<RawReportData> FetchDataAsync(ReportRequest r) { /* SQL magic */ return null!; }
    private FormattedData FormatData(RawReportData data, DateRange period) { /* transform */ return null!; }
}

// The caller — beautifully simple
public class ReportsController : ControllerBase
{
    private readonly IReportService _reportService;

    public ReportsController(IReportService reportService)
        => _reportService = reportService;

    [HttpPost("generate")]
    public async Task<IActionResult> Generate([FromBody] ReportRequest request)
    {
        // The controller has NO IDEA about SQL, caching, rendering.
        // It just asks for a report and gets one.
        var report = await _reportService.GenerateAsync(request);
        return Ok(report);
    }
}
```

### 🔑 Key Points
- Define **what** through interfaces and public methods
- Hide **how** in private methods and implementations
- Callers should work with the **simplest possible surface**
- Abstraction makes your code easier to test, replace, and understand

---

## 4. Inheritance

### The Analogy
Every company has employees. But a **Manager** is an employee who can also approve budgets. A **Contractor** is an employee who is paid differently. They share the core "employee" identity but have unique behaviors. The family tree.

### The Core Idea
Inheritance = a child class **gets everything** the parent has and can **add or modify** behavior.

```csharp
// Base class — the "parent" or "superclass"
public abstract class Employee
{
    public int Id { get; protected set; }
    public string Name { get; protected set; }
    public string Department { get; protected set; }

    protected Employee(int id, string name, string department)
    {
        Id = id;
        Name = name;
        Department = department;
    }

    // Every employee can do this
    public string GetDisplayName() => $"{Name} ({Department})";

    // This MUST be implemented differently per employee type
    // abstract = no implementation here, child MUST provide one
    public abstract decimal CalculateMonthlyCost();

    // virtual = has a default but children CAN override
    public virtual string GetPayslipDescription() => $"Employee: {Name}";
}

// Child class — FullTimeEmployee IS-A Employee
public class FullTimeEmployee : Employee
{
    public decimal AnnualSalary { get; private set; }
    public decimal BenefitsCost { get; private set; }

    public FullTimeEmployee(int id, string name, string department,
        decimal annualSalary, decimal benefitsCost)
        : base(id, name, department)  // Call parent constructor
    {
        AnnualSalary = annualSalary;
        BenefitsCost = benefitsCost;
    }

    // MUST implement because parent declared it abstract
    public override decimal CalculateMonthlyCost()
        => (AnnualSalary / 12) + BenefitsCost;

    // Overrides the default payslip description
    public override string GetPayslipDescription()
        => $"Full-Time Employee: {Name} | Annual: {AnnualSalary:C}";
}

// Another child class — Contractor IS-A Employee
public class Contractor : Employee
{
    public decimal HourlyRate { get; private set; }
    public int MonthlyHours { get; private set; }

    public Contractor(int id, string name, string department,
        decimal hourlyRate, int monthlyHours)
        : base(id, name, department)
    {
        HourlyRate = hourlyRate;
        MonthlyHours = monthlyHours;
    }

    public override decimal CalculateMonthlyCost()
        => HourlyRate * MonthlyHours;  // Completely different calculation

    // Does NOT override GetPayslipDescription — uses parent's default
}

// Manager extends FullTimeEmployee — adds management capabilities
public class Manager : FullTimeEmployee
{
    public decimal BudgetLimit { get; private set; }
    public List<Employee> DirectReports { get; private set; } = new();

    public Manager(int id, string name, string department,
        decimal annualSalary, decimal benefitsCost, decimal budgetLimit)
        : base(id, name, department, annualSalary, benefitsCost)
    {
        BudgetLimit = budgetLimit;
    }

    // Adds behavior that only Managers have
    public bool ApprovePurchaseOrder(decimal amount)
        => amount <= BudgetLimit;

    public void AddDirectReport(Employee employee)
        => DirectReports.Add(employee);

    // Overrides again — manager's cost includes team overhead
    public override decimal CalculateMonthlyCost()
        => base.CalculateMonthlyCost() + (BudgetLimit * 0.01m); // Management overhead
}

// Usage — treat all as Employee when you only need common behavior
var employees = new List<Employee>
{
    new FullTimeEmployee(1, "Sara Ahmed", "Finance", 72000m, 800m),
    new Contractor(2, "John Smith", "IT", 85m, 160),
    new Manager(3, "Layla Hassan", "Operations", 110000m, 1200m, 50000m)
};

// Works on ALL because CalculateMonthlyCost is in the base class
decimal totalMonthlyCost = employees.Sum(e => e.CalculateMonthlyCost());
Console.WriteLine($"Total monthly payroll: {totalMonthlyCost:C}");
// Output: Total monthly payroll: $22,950.00
```

### ⚠️ When NOT to Use Inheritance
Inheritance creates a tight coupling. Only use it when you have a true **IS-A** relationship. If you're just trying to reuse code, use **Composition** instead (covered in section 7).

```csharp
// ❌ BAD — inheritance for code reuse, not true IS-A
public class EmailSender { public void Send(string to, string body) { } }
public class InvoiceService : EmailSender { } // An Invoice IS NOT an EmailSender!

// ✅ GOOD — use composition
public class InvoiceService
{
    private readonly IEmailSender _emailSender; // HAS-A relationship
    public InvoiceService(IEmailSender emailSender) => _emailSender = emailSender;
}
```

---

## 5. Polymorphism

### The Analogy
You have a universal remote with one "Play" button. Press it when a DVD player is connected → it plays the DVD. Press it with a Blu-ray player → plays Blu-ray. Press it with a streaming device → plays the stream. **Same button, different behavior** depending on what's connected. That's polymorphism.

### The Core Idea
Polymorphism = **one interface, many behaviors**. The same method call produces different results depending on the actual type at runtime.

```csharp
// Two types of polymorphism in C#

// ─── 1. RUNTIME Polymorphism (Method Overriding) ────────────────────────────

public abstract class TaxCalculator
{
    public abstract decimal Calculate(decimal amount);
    public string GetDescription() => "Tax Calculator";
}

public class VatCalculator : TaxCalculator
{
    private readonly decimal _rate;
    public VatCalculator(decimal rate) => _rate = rate;

    public override decimal Calculate(decimal amount)
        => amount * _rate;
}

public class WithholdingTaxCalculator : TaxCalculator
{
    private readonly decimal _rate;
    private readonly decimal _threshold;

    public WithholdingTaxCalculator(decimal rate, decimal threshold)
    {
        _rate = rate;
        _threshold = threshold;
    }

    public override decimal Calculate(decimal amount)
        => amount > _threshold ? amount * _rate : 0;
}

public class ZeroTaxCalculator : TaxCalculator
{
    public override decimal Calculate(decimal amount) => 0; // Tax exempt
}

// The POWER of polymorphism — one line of code works for ALL tax types
TaxCalculator[] calculators =
{
    new VatCalculator(0.15m),
    new WithholdingTaxCalculator(0.05m, 10000m),
    new ZeroTaxCalculator()
};

decimal invoiceAmount = 15000m;
foreach (var calculator in calculators)
{
    // Same call, completely different behavior depending on the ACTUAL type
    Console.WriteLine($"Tax: {calculator.Calculate(invoiceAmount):C}");
}
// Output:
// Tax: $2,250.00   (VAT 15%)
// Tax: $750.00     (Withholding on amounts over 10k)
// Tax: $0.00       (Zero rate)


// ─── 2. COMPILE-TIME Polymorphism (Method Overloading) ──────────────────────

public class InvoiceFormatter
{
    // Same method name, different parameters — compiler picks the right one
    public string Format(Invoice invoice)
        => $"Invoice #{invoice.Id} — {invoice.TotalAmount:C}";

    public string Format(Invoice invoice, string currency)
        => $"Invoice #{invoice.Id} — {invoice.TotalAmount:C} ({currency})";

    public string Format(Invoice invoice, string currency, bool includeVat)
        => $"Invoice #{invoice.Id} — {invoice.TotalAmount:C} ({currency}){(includeVat ? " + VAT" : "")}";
}
```

### Practical Polymorphism — Payment Processing in ERP

```csharp
// Interface as the "universal remote button"
public interface IPaymentProcessor
{
    Task<PaymentResult> ProcessAsync(PaymentRequest request);
    bool Supports(PaymentMethod method);
}

// Different "devices" connected to the remote
public class BankTransferProcessor : IPaymentProcessor
{
    public bool Supports(PaymentMethod method) => method == PaymentMethod.BankTransfer;

    public async Task<PaymentResult> ProcessAsync(PaymentRequest request)
    {
        // Connect to banking API, validate IBAN, initiate transfer...
        Console.WriteLine($"Processing bank transfer: {request.Amount:C}");
        return new PaymentResult { Success = true, TransactionId = Guid.NewGuid().ToString() };
    }
}

public class CreditCardProcessor : IPaymentProcessor
{
    public bool Supports(PaymentMethod method) => method == PaymentMethod.CreditCard;

    public async Task<PaymentResult> ProcessAsync(PaymentRequest request)
    {
        // Connect to Stripe/PayPal, handle 3D Secure, tokenize card...
        Console.WriteLine($"Processing credit card: {request.Amount:C}");
        return new PaymentResult { Success = true, TransactionId = Guid.NewGuid().ToString() };
    }
}

public class CashProcessor : IPaymentProcessor
{
    public bool Supports(PaymentMethod method) => method == PaymentMethod.Cash;

    public async Task<PaymentResult> ProcessAsync(PaymentRequest request)
    {
        // Record cash transaction locally
        return new PaymentResult { Success = true, TransactionId = $"CASH-{DateTime.Now.Ticks}" };
    }
}

// The orchestrator — doesn't care WHICH processor, just calls ProcessAsync
public class PaymentService
{
    private readonly IEnumerable<IPaymentProcessor> _processors;

    public PaymentService(IEnumerable<IPaymentProcessor> processors)
        => _processors = processors;

    public async Task<PaymentResult> ProcessPaymentAsync(PaymentRequest request)
    {
        var processor = _processors.FirstOrDefault(p => p.Supports(request.Method))
            ?? throw new NotSupportedException($"No processor found for {request.Method}");

        // POLYMORPHISM — same line, different behavior at runtime
        return await processor.ProcessAsync(request);
    }
}
```

---

## 6. Interfaces vs Abstract Classes

### The Analogy
An **interface** is a **legal contract**: "If you want to be called an IPaymentProcessor, you MUST implement ProcessAsync." No code is shared, just a promise.

An **abstract class** is a **job template**: "Here's the common training material all managers share, but each must write their own performance review process."

```csharp
// ─── INTERFACE — Pure contract, no implementation ────────────────────────────
public interface IRepository<T>
{
    Task<T?> GetByIdAsync(int id);
    Task<IEnumerable<T>> GetAllAsync();
    Task AddAsync(T entity);
    Task UpdateAsync(T entity);
    Task DeleteAsync(int id);
}

// A class can implement MULTIPLE interfaces (C# doesn't allow multiple inheritance)
public class ProductRepository : IRepository<Product>, ICacheable, IDisposable
{
    // Must implement ALL members of ALL interfaces
    public async Task<Product?> GetByIdAsync(int id) { /* ... */ return null; }
    // ...
}


// ─── ABSTRACT CLASS — Partial implementation, shared code ────────────────────
public abstract class BaseRepository<T> : IRepository<T>
{
    protected readonly AppDbContext _context;
    protected readonly ILogger _logger;

    // Constructor — shared setup for ALL repositories
    protected BaseRepository(AppDbContext context, ILogger logger)
    {
        _context = context;
        _logger = logger;
    }

    // IMPLEMENTED — all repositories inherit this for free
    public async Task<IEnumerable<T>> GetAllAsync()
    {
        _logger.LogDebug("Fetching all {Type}", typeof(T).Name);
        return await _context.Set<T>().ToListAsync();
    }

    public async Task AddAsync(T entity)
    {
        await _context.Set<T>().AddAsync(entity);
        _logger.LogInformation("Added {Type}", typeof(T).Name);
    }

    // NOT IMPLEMENTED — each repository must handle its own specifics
    public abstract Task<T?> GetByIdAsync(int id);
    public abstract Task UpdateAsync(T entity);
    public abstract Task DeleteAsync(int id);
}

// Concrete repository — inherits shared code, implements specifics
public class InvoiceRepository : BaseRepository<Invoice>
{
    public InvoiceRepository(AppDbContext context, ILogger<InvoiceRepository> logger)
        : base(context, logger) { }

    public override async Task<Invoice?> GetByIdAsync(int id)
        => await _context.Invoices
            .Include(i => i.Items)        // Invoice-specific: load related data
            .Include(i => i.Customer)
            .FirstOrDefaultAsync(i => i.Id == id);

    public override async Task UpdateAsync(Invoice invoice)
    {
        invoice.LastModified = DateTime.UtcNow;  // Invoice-specific logic
        _context.Invoices.Update(invoice);
    }

    public override async Task DeleteAsync(int id)
    {
        var invoice = await GetByIdAsync(id)
            ?? throw new NotFoundException($"Invoice {id} not found.");

        // Invoice-specific: soft delete instead of hard delete
        invoice.IsDeleted = true;
        invoice.DeletedAt = DateTime.UtcNow;
        _context.Invoices.Update(invoice);
    }

    // Extra methods specific to invoices — not in the interface
    public async Task<IEnumerable<Invoice>> GetOverdueAsync()
        => await _context.Invoices
            .Where(i => i.DueDate < DateTime.Today && !i.IsPaid && !i.IsDeleted)
            .ToListAsync();
}
```

### Decision Guide — Interface or Abstract Class?

| Question | Interface | Abstract Class |
|---|---|---|
| Multiple inheritance needed? | ✅ Yes | ❌ No (one only) |
| Shared implementation to reuse? | ❌ No | ✅ Yes |
| Defining a capability/role? | ✅ Yes | ❌ No |
| Defining a family of related things? | ❌ No | ✅ Yes |
| Can be implemented by unrelated classes? | ✅ Yes | ❌ No |

**Rule of thumb:** Default to interfaces. Use abstract classes when you have concrete code to share across a family of related types.

---

## 7. Composition over Inheritance

### The Analogy
Instead of inheriting from a "Swiss Army Knife" class to get a blade, scissors, and a screwdriver — you BUILD your knife by combining separate tools. **Lego blocks, not family trees.**

### Why This Matters
Inheritance creates rigid hierarchies. If you need a new combination, you often end up creating an explosion of subclasses. Composition is flexible — mix and match behaviors.

```csharp
// ❌ BAD — inheritance explosion
public class Employee { }
public class FullTimeEmployee : Employee { }
public class PartTimeEmployee : Employee { }
public class FullTimeEmployeeWithHealthcare : FullTimeEmployee { }
public class PartTimeEmployeeWithHealthcare : PartTimeEmployee { }
public class FullTimeEmployeeWithHealthcareAndBonus : FullTimeEmployeeWithHealthcare { }
// → Adding one new feature doubles the number of classes!

// ✅ GOOD — compose behaviors from small, focused pieces

// Small, focused capabilities (interfaces)
public interface ISalaryCalculator
{
    decimal CalculateMonthlyPay(EmployeeProfile profile);
}

public interface IBenefitsProvider
{
    IEnumerable<Benefit> GetBenefits(EmployeeProfile profile);
}

public interface ILeavePolicy
{
    int GetAnnualLeaveDays(EmployeeProfile profile);
}

// Implementations of each capability
public class FullTimeSalaryCalculator : ISalaryCalculator
{
    public decimal CalculateMonthlyPay(EmployeeProfile profile)
        => profile.AnnualSalary / 12;
}

public class PartTimeSalaryCalculator : ISalaryCalculator
{
    public decimal CalculateMonthlyPay(EmployeeProfile profile)
        => profile.HourlyRate * profile.MonthlyHours;
}

public class FullBenefitsProvider : IBenefitsProvider
{
    public IEnumerable<Benefit> GetBenefits(EmployeeProfile profile)
        => new[] { Benefit.HealthInsurance, Benefit.DentalInsurance, Benefit.Pension };
}

public class NoBenefitsProvider : IBenefitsProvider
{
    public IEnumerable<Benefit> GetBenefits(EmployeeProfile profile)
        => Enumerable.Empty<Benefit>();
}

public class StandardLeavePolicy : ILeavePolicy
{
    public int GetAnnualLeaveDays(EmployeeProfile profile) => 21;
}

public class ContractorLeavePolicy : ILeavePolicy
{
    public int GetAnnualLeaveDays(EmployeeProfile profile) => 0; // No leave
}

// The Employee class composes its behavior from injected pieces
public class Employee
{
    private readonly ISalaryCalculator _salaryCalculator;
    private readonly IBenefitsProvider _benefitsProvider;
    private readonly ILeavePolicy _leavePolicy;

    public EmployeeProfile Profile { get; }

    // Compose at construction — inject the behaviors you need
    public Employee(
        EmployeeProfile profile,
        ISalaryCalculator salaryCalculator,
        IBenefitsProvider benefitsProvider,
        ILeavePolicy leavePolicy)
    {
        Profile = profile;
        _salaryCalculator = salaryCalculator;
        _benefitsProvider = benefitsProvider;
        _leavePolicy = leavePolicy;
    }

    public decimal GetMonthlyPay() => _salaryCalculator.CalculateMonthlyPay(Profile);
    public IEnumerable<Benefit> GetBenefits() => _benefitsProvider.GetBenefits(Profile);
    public int GetAnnualLeaveDays() => _leavePolicy.GetAnnualLeaveDays(Profile);
}

// Create any combination without new classes
var fullTimeEmployee = new Employee(
    profile,
    new FullTimeSalaryCalculator(),
    new FullBenefitsProvider(),
    new StandardLeavePolicy());

var contractor = new Employee(
    profile,
    new PartTimeSalaryCalculator(),
    new NoBenefitsProvider(),
    new ContractorLeavePolicy());

// Adding a new "Senior" leave policy? Just create ONE new class.
// No existing classes change. No explosion of subclasses.
```

---

## 8. Static vs Instance

### The Analogy
An **instance** method is like calling YOUR bank account's balance — it's specific to you. A **static** method is like calling the bank's public phone number — it belongs to the bank (the class itself), not to any specific account.

```csharp
public class CurrencyConverter
{
    // ─── STATIC — belongs to the CLASS, not any object ───────────────────────
    // No object needed to call this
    private static readonly Dictionary<string, decimal> _rates = new()
    {
        ["USD"] = 1.0m,
        ["EUR"] = 0.92m,
        ["GBP"] = 0.79m
    };

    // Call as: CurrencyConverter.GetRate("EUR")
    public static decimal GetRate(string currency)
        => _rates.TryGetValue(currency, out var rate)
            ? rate
            : throw new ArgumentException($"Unknown currency: {currency}");

    // Static factory method — creates objects
    public static CurrencyConverter Create(string baseCurrency)
        => new CurrencyConverter(baseCurrency);


    // ─── INSTANCE — belongs to a SPECIFIC OBJECT ────────────────────────────
    private readonly string _baseCurrency;
    private readonly List<ConversionRecord> _history = new();

    // Constructor — creates an instance
    private CurrencyConverter(string baseCurrency)
        => _baseCurrency = baseCurrency;

    // Call as: converter.Convert(100, "EUR")
    public decimal Convert(decimal amount, string toCurrency)
    {
        var baseRate = GetRate(_baseCurrency);    // Can call static from instance
        var targetRate = GetRate(toCurrency);
        var result = amount * (targetRate / baseRate);

        _history.Add(new ConversionRecord(amount, _baseCurrency, result, toCurrency));
        return result;
    }

    public IReadOnlyList<ConversionRecord> History => _history.AsReadOnly();
}

// Usage
var rate = CurrencyConverter.GetRate("EUR");         // Static — no object needed
var converter = CurrencyConverter.Create("USD");     // Factory creates object
var euros = converter.Convert(1000m, "EUR");         // Instance method
```

### ⚠️ Static Pitfalls in ERP
```csharp
// ❌ BAD — static mutable state causes bugs in multi-user systems
public static class UserContext
{
    public static string CurrentUserId { get; set; } = ""; // SHARED across ALL requests!
    // User A's request sets this to "user-1"
    // User B's request sets it to "user-2"
    // Now User A's code reads "user-2" — data breach!
}

// ✅ GOOD — scoped to the current request via DI
public class UserContext : IUserContext
{
    private readonly IHttpContextAccessor _httpContextAccessor;
    public UserContext(IHttpContextAccessor accessor) => _httpContextAccessor = accessor;

    public string CurrentUserId
        => _httpContextAccessor.HttpContext?.User.FindFirst("sub")?.Value
           ?? throw new UnauthorizedAccessException("No authenticated user.");
}
// Register as Scoped in Program.cs — each request gets its own instance
```

---

## 9. Value Types vs Reference Types

### The Analogy
**Value type** = you hand someone a photocopy of a document. They can write on their copy — yours is unchanged.
**Reference type** = you hand someone the address of a document in a filing cabinet. If they change it, you BOTH see the change because you're both pointing to the same physical document.

```csharp
// ─── VALUE TYPES (struct, int, decimal, DateTime, bool, enum) ────────────────
// Stored on the STACK. Copied when assigned.

var price1 = 100.0m;     // decimal is a value type
var price2 = price1;     // COPY is made
price2 = 200.0m;
Console.WriteLine(price1);  // Still 100.0 — price1 was not affected

// struct is a value type
public struct Money
{
    public decimal Amount { get; }
    public string Currency { get; }

    public Money(decimal amount, string currency)
    {
        Amount = amount;
        Currency = currency;
    }

    public Money Add(Money other)
    {
        if (Currency != other.Currency)
            throw new InvalidOperationException("Cannot add different currencies.");
        return new Money(Amount + other.Amount, Currency); // Returns NEW struct
    }

    public override string ToString() => $"{Amount:N2} {Currency}";
}

var price = new Money(100m, "USD");
var tax   = new Money(15m, "USD");
var total = price.Add(tax);  // New Money struct — originals unchanged


// ─── REFERENCE TYPES (class, interface, array, string*) ──────────────────────
// Stored on the HEAP. Assignment copies the REFERENCE (address), not the data.

public class ShoppingCart
{
    public List<CartItem> Items { get; set; } = new();
    public decimal Total => Items.Sum(i => i.Price);
}

var cart1 = new ShoppingCart();
cart1.Items.Add(new CartItem("Laptop", 999m));

var cart2 = cart1;           // cart2 points to THE SAME object in memory
cart2.Items.Add(new CartItem("Mouse", 29m));

Console.WriteLine(cart1.Total);  // 1028 — cart1 was affected too!
Console.WriteLine(cart2.Total);  // 1028 — same object

// To avoid this: clone/copy the object
var cart3 = new ShoppingCart
{
    Items = cart1.Items.Select(i => new CartItem(i.Name, i.Price)).ToList()
};
cart3.Items.Add(new CartItem("Keyboard", 79m));

Console.WriteLine(cart1.Total);  // Still 1028 — cart3 is independent
Console.WriteLine(cart3.Total);  // 1107


// ─── WHY THIS MATTERS in ERP ─────────────────────────────────────────────────

// Bug example: modifying a "copy" that is actually the same object
var originalOrder = await _orderRepository.GetByIdAsync(orderId);
var orderToModify = originalOrder;  // NOT a copy — same object!

orderToModify.Status = OrderStatus.Cancelled;
// originalOrder.Status is ALSO Cancelled now, even though we didn't intend to change it
// This is especially dangerous before SaveChanges() is called

// ✅ Safe: Use record types with non-destructive mutation
public record OrderDto(int Id, string Status, decimal Amount)
{
    // Records have value-based equality and are easy to copy
}

var modifiedOrder = originalOrder with { Status = "Cancelled" }; // New object, original unchanged
```

---

## 10. Sealed, Virtual, Override, New

### The Keyword Quartet — Quick Reference

```csharp
// virtual — "Children, you MAY override this"
// override — "I AM overriding the parent's virtual method"
// sealed — "No further overriding allowed" OR "This class cannot be inherited"
// new — "I'm HIDING the parent's method (not overriding it)" — usually a code smell

public class ReportBase
{
    public virtual string GetTitle() => "Base Report";      // CAN be overridden
    public string GetVersion() => "v1.0";                   // CANNOT be overridden (not virtual)
    public virtual string GetFormat() => "PDF";             // CAN be overridden
}

public class FinancialReport : ReportBase
{
    public override string GetTitle() => "Financial Report";  // OVERRIDES — polymorphism works

    // 'new' HIDES the parent method — does NOT participate in polymorphism
    public new string GetVersion() => "v2.0";  // ⚠️ Hiding, not overriding

    public sealed override string GetFormat() => "XLSX";    // Override AND seal — no further overriding
}

public class QuarterlyReport : FinancialReport
{
    public override string GetTitle() => "Q1 Financial Report";  // Still polymorphic

    // public override string GetFormat() => "CSV";  ← COMPILER ERROR — GetFormat is sealed
}

// The difference between override and new (CRITICAL to understand)
ReportBase r1 = new FinancialReport();
Console.WriteLine(r1.GetTitle());    // "Financial Report" ← override works via polymorphism
Console.WriteLine(r1.GetVersion()); // "v1.0"            ← 'new' does NOT — base version called

FinancialReport r2 = new FinancialReport();
Console.WriteLine(r2.GetVersion()); // "v2.0"            ← 'new' works when using derived type directly

// Sealed class — cannot be subclassed at all
public sealed class TaxRateConfig
{
    // Configuration that should never be tampered with by inheritance
    public decimal StandardVatRate { get; } = 0.15m;
    public decimal ZeroRate { get; } = 0m;
}

// public class MyTaxConfig : TaxRateConfig { }  ← COMPILER ERROR — sealed
```

---
---

# PART 2 — SOLID PRINCIPLES

> SOLID isn't a checklist. It's a set of instincts that, once internalized, prevent 90% of software design problems before they happen.

---

## 11. S — Single Responsibility

> **"A class should have only ONE reason to change."**

### The Analogy
A chef cooks. A waiter serves. An accountant manages bills. If your chef also serves tables, manages the cash register, AND does the inventory — when something goes wrong, everything is affected. One person (class), one responsibility.

```csharp
// ❌ BAD — This class does FAR too much
public class InvoiceManager
{
    public Invoice CreateInvoice(Order order) { /* create */ return null!; }

    // Reason 1 to change: invoice business logic changes
    public decimal CalculateTax(Invoice invoice) { return 0; }

    // Reason 2 to change: database schema changes
    public void SaveToDatabase(Invoice invoice) { /* SQL */ }

    // Reason 3 to change: email template or provider changes
    public void SendInvoiceEmail(Invoice invoice, string to) { /* SMTP */ }

    // Reason 4 to change: PDF library changes
    public byte[] GeneratePdf(Invoice invoice) { /* PDF rendering */ return null!; }

    // Reason 5 to change: logging format changes
    public void LogInvoiceCreated(Invoice invoice) { /* logging */ }
}
// If you need to change the PDF library, you have to touch InvoiceManager.
// If you change the email provider, you touch InvoiceManager.
// One class, five reasons to change. Fragile, untestable, unmaintainable.


// ✅ GOOD — Each class has ONE responsibility

// Responsibility: Invoice business logic
public class InvoiceService
{
    private readonly IInvoiceRepository _repository;
    private readonly ITaxCalculator _taxCalculator;

    public InvoiceService(IInvoiceRepository repository, ITaxCalculator taxCalculator)
    {
        _repository = repository;
        _taxCalculator = taxCalculator;
    }

    public async Task<Invoice> CreateAsync(Order order)
    {
        var invoice = Invoice.FromOrder(order);
        invoice.TaxAmount = _taxCalculator.Calculate(invoice.SubTotal);
        await _repository.SaveAsync(invoice);
        return invoice;
    }
}

// Responsibility: Tax calculation
public class VatTaxCalculator : ITaxCalculator
{
    private readonly decimal _rate;
    public VatTaxCalculator(decimal rate) => _rate = rate;
    public decimal Calculate(decimal amount) => amount * _rate;
}

// Responsibility: Data persistence
public class InvoiceRepository : IInvoiceRepository
{
    private readonly AppDbContext _context;
    public InvoiceRepository(AppDbContext context) => _context = context;
    public async Task SaveAsync(Invoice invoice) { await _context.SaveChangesAsync(); }
    public async Task<Invoice?> GetByIdAsync(int id) => await _context.Invoices.FindAsync(id);
}

// Responsibility: Email notifications
public class InvoiceEmailService
{
    private readonly IEmailSender _emailSender;
    private readonly ITemplateRenderer _renderer;

    public InvoiceEmailService(IEmailSender emailSender, ITemplateRenderer renderer)
    {
        _emailSender = emailSender;
        _renderer = renderer;
    }

    public async Task SendInvoiceAsync(Invoice invoice, string recipientEmail)
    {
        var html = await _renderer.RenderAsync("invoice-email", invoice);
        await _emailSender.SendAsync(recipientEmail, "Your Invoice", html);
    }
}

// Responsibility: PDF generation
public class InvoicePdfGenerator
{
    public byte[] Generate(Invoice invoice) { /* PDF logic */ return Array.Empty<byte>(); }
}

// Now: changing the PDF library ONLY touches InvoicePdfGenerator.
// Changing email provider ONLY touches InvoiceEmailService.
// Each class is independently testable.
```

---

## 12. O — Open/Closed

> **"Open for extension, Closed for modification."**

### The Analogy
Think of a power strip. When you buy a new device, you plug it in — you don't rewire the power strip. The power strip is **closed for modification** (you don't change its internals) but **open for extension** (you can plug in new things).

```csharp
// ❌ BAD — Every new discount type requires modifying this class
public class DiscountCalculator
{
    public decimal Calculate(Order order, string discountType)
    {
        // Violates Open/Closed — adding "LoyaltyDiscount" means touching this method
        switch (discountType)
        {
            case "Seasonal":   return order.Total * 0.10m;
            case "Bulk":       return order.Quantity >= 100 ? order.Total * 0.15m : 0;
            case "Employee":   return order.Total * 0.20m;
            // case "Loyalty": ← Must modify this class to add new discount types
            default:           return 0;
        }
    }
}


// ✅ GOOD — New discount types extend the system, no existing code changes

// The extension point
public interface IDiscountStrategy
{
    bool Applies(Order order);
    decimal Calculate(Order order);
    string Description { get; }
}

// Existing discounts — never need to change
public class SeasonalDiscount : IDiscountStrategy
{
    public string Description => "Seasonal 10% Discount";
    public bool Applies(Order order) => DateTime.Now.Month is 11 or 12; // Nov/Dec
    public decimal Calculate(Order order) => order.Total * 0.10m;
}

public class BulkDiscount : IDiscountStrategy
{
    private const int MinimumQuantity = 100;
    public string Description => "Bulk Order 15% Discount";
    public bool Applies(Order order) => order.Quantity >= MinimumQuantity;
    public decimal Calculate(Order order) => order.Total * 0.15m;
}

public class EmployeeDiscount : IDiscountStrategy
{
    public string Description => "Employee 20% Discount";
    public bool Applies(Order order) => order.CustomerType == CustomerType.Employee;
    public decimal Calculate(Order order) => order.Total * 0.20m;
}

// NEW discount added WITHOUT touching any existing code ← Open for extension
public class LoyaltyDiscount : IDiscountStrategy
{
    private const int MinimumOrderCount = 10;
    public string Description => "Loyalty Customer 5% Discount";
    public bool Applies(Order order) => order.Customer.TotalOrderCount >= MinimumOrderCount;
    public decimal Calculate(Order order) => order.Total * 0.05m;
}

// The calculator — never changes when new discounts are added
public class DiscountCalculator
{
    private readonly IEnumerable<IDiscountStrategy> _strategies;

    public DiscountCalculator(IEnumerable<IDiscountStrategy> strategies)
        => _strategies = strategies;

    public decimal CalculateBestDiscount(Order order)
    {
        // Apply the best applicable discount
        return _strategies
            .Where(s => s.Applies(order))
            .Select(s => s.Calculate(order))
            .DefaultIfEmpty(0)
            .Max();
    }

    public IEnumerable<string> GetApplicableDiscounts(Order order)
        => _strategies
            .Where(s => s.Applies(order))
            .Select(s => s.Description);
}

// In Program.cs — register all discount strategies
builder.Services.AddScoped<IDiscountStrategy, SeasonalDiscount>();
builder.Services.AddScoped<IDiscountStrategy, BulkDiscount>();
builder.Services.AddScoped<IDiscountStrategy, EmployeeDiscount>();
builder.Services.AddScoped<IDiscountStrategy, LoyaltyDiscount>();
// Adding a new discount? Register it here. Nothing else changes.
builder.Services.AddScoped<DiscountCalculator>();
```

---

## 13. L — Liskov Substitution

> **"If S is a subtype of T, objects of type T may be replaced with objects of type S without breaking the program."**

### The Analogy
If I hand you "a bird" and you try to make it fly, you shouldn't get an exception. If I gave you a Penguin (which IS-A Bird but CAN'T fly), your code breaks. A Penguin is NOT a proper substitute for a generic Bird in that context.

```csharp
// ❌ BAD — Violates Liskov Substitution
public abstract class Document
{
    public virtual void Print() { /* print */ }
    public virtual void Edit() { /* edit */ }
    public virtual void Delete() { /* delete */ }
}

public class PdfDocument : Document
{
    public override void Edit()
    {
        // PDFs can't be edited this way
        throw new NotSupportedException("Cannot edit a PDF!");
        // ← BREAKS Liskov! Code expecting Document.Edit() now throws unexpectedly
    }
}

// Code that works with Document — suddenly breaks with PdfDocument
void ProcessDocument(Document doc)
{
    doc.Print();
    doc.Edit();    // BOOM — throws when doc is actually a PdfDocument
    doc.Delete();
}


// ✅ GOOD — Design the hierarchy to honor the contract

// Separate capabilities into interfaces — no class promises what it can't deliver
public interface IPrintable { void Print(); }
public interface IEditable  { void Edit(); }
public interface IDeletable { void Delete(); }

// Each class promises ONLY what it can actually do
public class WordDocument : IPrintable, IEditable, IDeletable
{
    public void Print()  { /* print */ }
    public void Edit()   { /* edit */ }
    public void Delete() { /* delete */ }
}

public class PdfDocument : IPrintable, IDeletable
{
    // PDF honestly says: I can print and delete, but NOT edit
    public void Print()  { /* print */ }
    public void Delete() { /* delete */ }
    // No Edit() — no false promises!
}

public class ReadOnlyReport : IPrintable
{
    // A generated report can only be printed
    public void Print() { /* print */ }
}

// Code that uses these is honest about what it needs
void PrintDocument(IPrintable doc) => doc.Print();    // Works with ALL three
void EditDocument(IEditable doc)   => doc.Edit();     // Only called with Word docs


// ─── ERP Example: Liskov and Payment Methods ─────────────────────────────────

// ❌ BAD — CashPayment breaks the promise
public abstract class Payment
{
    public abstract PaymentResult Refund(decimal amount); // All payments should support refunds
}

public class CashPayment : Payment
{
    public override PaymentResult Refund(decimal amount)
        => throw new NotSupportedException("Can't refund cash automatically!");
    // Breaks Liskov — code using Payment.Refund() breaks for CashPayment
}

// ✅ GOOD — Be honest about capabilities
public interface IPayment
{
    Task<PaymentResult> ChargeAsync(decimal amount);
}

public interface IRefundablePayment : IPayment
{
    Task<PaymentResult> RefundAsync(decimal amount);
}

public class CreditCardPayment : IRefundablePayment  // Supports refunds
{
    public Task<PaymentResult> ChargeAsync(decimal amount) => Task.FromResult(new PaymentResult());
    public Task<PaymentResult> RefundAsync(decimal amount) => Task.FromResult(new PaymentResult());
}

public class CashPayment : IPayment  // Charge only — no false promises
{
    public Task<PaymentResult> ChargeAsync(decimal amount) => Task.FromResult(new PaymentResult());
}
```

---

## 14. I — Interface Segregation

> **"Clients should not be forced to depend on interfaces they do not use."**

### The Analogy
Imagine a job application form that asks ALL applicants — whether applying for janitor or CEO — to fill out their stock portfolio details, PhD dissertations, and professional sports career. Most people are forced to answer N/A to 80% of the form. The form is not segregated for its audience.

```csharp
// ❌ BAD — One fat interface forces ALL implementors to deal with EVERYTHING
public interface IEmployee
{
    // Basic info — every employee needs this
    string GetName();
    string GetDepartment();

    // Finance-specific — contractors don't have salary
    decimal GetAnnualSalary();
    void ProcessPayroll();

    // Management-specific — regular employees don't manage budgets
    decimal GetBudgetLimit();
    bool ApprovePurchaseOrder(decimal amount);

    // HR-specific — not relevant to contractors
    int GetVacationDays();
    void RequestLeave(int days);

    // IT-specific — only needed for system access
    IEnumerable<string> GetSystemPermissions();
}

// Contractor is FORCED to implement salary, budgets, vacation, permissions
// Most of these will throw NotImplementedException — a violation and a lie
public class ContractorEmployee : IEmployee
{
    public string GetName() => "John Smith";
    public string GetDepartment() => "IT";
    public decimal GetAnnualSalary() => throw new NotImplementedException(); // Forced lie
    public void ProcessPayroll() => throw new NotImplementedException();     // Forced lie
    public decimal GetBudgetLimit() => throw new NotImplementedException();  // Forced lie
    // ... 5 more forced lies
}


// ✅ GOOD — Small, focused interfaces that clients opt into

// Core — everyone
public interface IEmployee
{
    int Id { get; }
    string Name { get; }
    string Department { get; }
}

// Opt-in capabilities
public interface ISalariedEmployee
{
    decimal AnnualSalary { get; }
    void ProcessPayroll();
}

public interface IManager
{
    decimal BudgetLimit { get; }
    bool ApprovePurchaseOrder(decimal amount);
    IEnumerable<IEmployee> GetDirectReports();
}

public interface ILeaveEligible
{
    int RemainingVacationDays { get; }
    void RequestLeave(int days);
}

public interface ISystemUser
{
    IEnumerable<string> GetPermissions();
    bool HasPermission(string permission);
}

// Each class implements ONLY what applies to it — no lies, no NotImplementedException
public class FullTimeStaff : IEmployee, ISalariedEmployee, ILeaveEligible, ISystemUser
{
    public int Id { get; } = 1;
    public string Name { get; } = "Sara";
    public string Department { get; } = "Finance";
    public decimal AnnualSalary { get; } = 60000m;
    public int RemainingVacationDays { get; private set; } = 21;

    public void ProcessPayroll() { /* process */ }
    public void RequestLeave(int days) { RemainingVacationDays -= days; }
    public IEnumerable<string> GetPermissions() => new[] { "finance.view", "finance.edit" };
    public bool HasPermission(string p) => GetPermissions().Contains(p);
}

public class Contractor : IEmployee, ISystemUser
{
    public int Id { get; } = 2;
    public string Name { get; } = "John";
    public string Department { get; } = "IT";
    // NO salary, NO leave, NO budget — just core identity and system access

    public IEnumerable<string> GetPermissions() => new[] { "dev.read", "dev.deploy" };
    public bool HasPermission(string p) => GetPermissions().Contains(p);
}

public class DepartmentManager : IEmployee, ISalariedEmployee, ILeaveEligible, IManager, ISystemUser
{
    public int Id { get; } = 3;
    public string Name { get; } = "Layla";
    public string Department { get; } = "Operations";
    public decimal AnnualSalary { get; } = 110000m;
    public decimal BudgetLimit { get; } = 50000m;
    public int RemainingVacationDays { get; private set; } = 25;

    public bool ApprovePurchaseOrder(decimal amount) => amount <= BudgetLimit;
    public IEnumerable<IEmployee> GetDirectReports() => new List<IEmployee>();
    public void ProcessPayroll() { /* process */ }
    public void RequestLeave(int days) { RemainingVacationDays -= days; }
    public IEnumerable<string> GetPermissions() => new[] { "finance.approve", "hr.view", "ops.manage" };
    public bool HasPermission(string p) => GetPermissions().Contains(p);
}
```

---

## 15. D — Dependency Inversion

> **"High-level modules should not depend on low-level modules. Both should depend on abstractions."**

### The Analogy
Your laptop doesn't care whether you plug in a Logitech mouse or an Apple mouse. It depends on the **USB standard** (abstraction), not on a specific mouse brand. You can swap mice without changing the laptop. The laptop has **inverted** its dependency to an abstraction.

```csharp
// ❌ BAD — High-level depends directly on low-level
public class OrderService
{
    // Direct dependency on concrete classes — tightly coupled
    private readonly SqlServerOrderRepository _repository;  // Low-level detail
    private readonly SmtpEmailService _emailService;         // Low-level detail
    private readonly FileSystemLogger _logger;               // Low-level detail

    public OrderService()  // Creates its own dependencies — the worst!
    {
        _repository = new SqlServerOrderRepository("connection string hardcoded here");
        _emailService = new SmtpEmailService("smtp.company.com", 587);
        _logger = new FileSystemLogger("C:\\logs\\orders.log");
    }

    // To switch from SQL Server to PostgreSQL: modify OrderService.
    // To switch email providers: modify OrderService.
    // To test OrderService: you MUST have a real DB, real SMTP, real file system.
    // Completely untestable. Completely rigid.
}


// ✅ GOOD — Depend on abstractions (interfaces), not concretions

// Abstractions (interfaces) — the "USB standard"
public interface IOrderRepository
{
    Task<Order?> GetByIdAsync(int id);
    Task SaveAsync(Order order);
}

public interface INotificationService
{
    Task NotifyOrderCreatedAsync(Order order);
}

// High-level module — depends ONLY on abstractions
public class OrderService
{
    private readonly IOrderRepository _repository;       // Abstraction
    private readonly INotificationService _notification; // Abstraction
    private readonly ILogger<OrderService> _logger;      // Abstraction

    // Dependencies INJECTED from outside — Dependency Injection
    public OrderService(
        IOrderRepository repository,
        INotificationService notification,
        ILogger<OrderService> logger)
    {
        _repository = repository;
        _notification = notification;
        _logger = logger;
    }

    public async Task<Order> CreateOrderAsync(CreateOrderRequest request)
    {
        var order = Order.Create(request);
        await _repository.SaveAsync(order);
        _logger.LogInformation("Order {OrderId} created", order.Id);
        await _notification.NotifyOrderCreatedAsync(order);
        return order;
    }
    // OrderService has ZERO idea about SQL, SMTP, or file paths.
    // It only knows the WHAT, not the HOW.
}

// Low-level implementations — depend on the same abstractions
public class SqlServerOrderRepository : IOrderRepository
{
    private readonly AppDbContext _context;
    public SqlServerOrderRepository(AppDbContext context) => _context = context;

    public async Task<Order?> GetByIdAsync(int id)
        => await _context.Orders.FindAsync(id);

    public async Task SaveAsync(Order order)
    {
        _context.Orders.Add(order);
        await _context.SaveChangesAsync();
    }
}

public class EmailNotificationService : INotificationService
{
    private readonly IEmailSender _emailSender;
    public EmailNotificationService(IEmailSender emailSender) => _emailSender = emailSender;

    public async Task NotifyOrderCreatedAsync(Order order)
        => await _emailSender.SendAsync(order.CustomerEmail,
            "Order Confirmation", $"Order #{order.Id} received.");
}

// In TESTS — swap in fakes with ZERO changes to OrderService
public class FakeOrderRepository : IOrderRepository
{
    private readonly List<Order> _orders = new();
    public Task<Order?> GetByIdAsync(int id)
        => Task.FromResult(_orders.FirstOrDefault(o => o.Id == id));
    public Task SaveAsync(Order order) { _orders.Add(order); return Task.CompletedTask; }
}

// In Program.cs — wire up the real implementations
builder.Services.AddScoped<IOrderRepository, SqlServerOrderRepository>();
builder.Services.AddScoped<INotificationService, EmailNotificationService>();
builder.Services.AddScoped<OrderService>();

// Switching to PostgreSQL? Only change the registration line.
// Switching to SMS notifications? Only change the registration line.
// OrderService never changes.
```

---
---

# PART 3 — DESIGN PATTERNS

> Design patterns are **proven solutions to recurring problems**. They're not rules — they're tools. Use them when the problem appears, not just to seem clever.

---

## 16. Repository Pattern

**Problem:** Your business logic is scattered with SQL queries. Changing the database means touching every service.
**Solution:** A repository is a collection-like interface that hides all data access behind a clean API.

```csharp
// Interface — what operations are available
public interface IProductRepository
{
    Task<Product?> GetByIdAsync(int id);
    Task<Product?> GetBySkuAsync(string sku);
    Task<IEnumerable<Product>> GetLowStockAsync(int threshold);
    Task<IEnumerable<Product>> GetByCategoryAsync(int categoryId);
    Task<int> AddAsync(Product product);
    Task UpdateAsync(Product product);
    Task<bool> ExistsAsync(string sku);
}

// Implementation — ALL data access logic lives here
public class ProductRepository : IProductRepository
{
    private readonly AppDbContext _context;

    public ProductRepository(AppDbContext context) => _context = context;

    public async Task<Product?> GetByIdAsync(int id)
        => await _context.Products
            .Include(p => p.Category)
            .Include(p => p.StockEntries)
            .FirstOrDefaultAsync(p => p.Id == id && !p.IsDeleted);

    public async Task<Product?> GetBySkuAsync(string sku)
        => await _context.Products
            .AsNoTracking()
            .FirstOrDefaultAsync(p => p.Sku == sku);

    public async Task<IEnumerable<Product>> GetLowStockAsync(int threshold)
        => await _context.Products
            .Where(p => p.CurrentStock <= threshold && p.IsActive)
            .OrderBy(p => p.CurrentStock)
            .ToListAsync();

    public async Task<int> AddAsync(Product product)
    {
        await _context.Products.AddAsync(product);
        await _context.SaveChangesAsync();
        return product.Id;
    }

    public async Task UpdateAsync(Product product)
    {
        product.LastModifiedAt = DateTime.UtcNow;
        _context.Products.Update(product);
        await _context.SaveChangesAsync();
    }

    public async Task<bool> ExistsAsync(string sku)
        => await _context.Products.AnyAsync(p => p.Sku == sku);
}

// Usage in service — ZERO SQL knowledge needed here
public class InventoryService
{
    private readonly IProductRepository _products;
    private readonly INotificationService _notifications;

    public InventoryService(IProductRepository products, INotificationService notifications)
    {
        _products = products;
        _notifications = notifications;
    }

    public async Task CheckLowStockAsync()
    {
        const int LowStockThreshold = 10;
        var lowStockProducts = await _products.GetLowStockAsync(LowStockThreshold);

        foreach (var product in lowStockProducts)
            await _notifications.SendLowStockAlertAsync(product);
    }
}
```

---

## 17. Unit of Work Pattern

**Problem:** You have multiple repository operations that must ALL succeed or ALL fail together. A sale should deduct inventory AND create an invoice — not one without the other.
**Solution:** Unit of Work groups operations into a single transaction.

```csharp
public interface IUnitOfWork : IDisposable
{
    IOrderRepository Orders { get; }
    IProductRepository Products { get; }
    IInvoiceRepository Invoices { get; }
    ICustomerRepository Customers { get; }

    Task<int> SaveChangesAsync(CancellationToken cancellationToken = default);
    Task BeginTransactionAsync();
    Task CommitAsync();
    Task RollbackAsync();
}

public class UnitOfWork : IUnitOfWork
{
    private readonly AppDbContext _context;
    private IDbContextTransaction? _transaction;

    public IOrderRepository Orders { get; }
    public IProductRepository Products { get; }
    public IInvoiceRepository Invoices { get; }
    public ICustomerRepository Customers { get; }

    public UnitOfWork(AppDbContext context,
        IOrderRepository orders,
        IProductRepository products,
        IInvoiceRepository invoices,
        ICustomerRepository customers)
    {
        _context = context;
        Orders = orders;
        Products = products;
        Invoices = invoices;
        Customers = customers;
    }

    public async Task<int> SaveChangesAsync(CancellationToken cancellationToken = default)
        => await _context.SaveChangesAsync(cancellationToken);

    public async Task BeginTransactionAsync()
        => _transaction = await _context.Database.BeginTransactionAsync();

    public async Task CommitAsync()
    {
        await _context.SaveChangesAsync();
        if (_transaction != null)
            await _transaction.CommitAsync();
    }

    public async Task RollbackAsync()
    {
        if (_transaction != null)
            await _transaction.RollbackAsync();
    }

    public void Dispose() => _transaction?.Dispose();
}

// Usage — all-or-nothing sales processing
public class SalesService
{
    private readonly IUnitOfWork _uow;

    public SalesService(IUnitOfWork uow) => _uow = uow;

    public async Task ProcessSaleAsync(SaleRequest request)
    {
        await _uow.BeginTransactionAsync();
        try
        {
            // Step 1: Validate and reserve inventory
            var product = await _uow.Products.GetByIdAsync(request.ProductId)
                ?? throw new NotFoundException($"Product {request.ProductId} not found.");

            if (product.CurrentStock < request.Quantity)
                throw new InsufficientStockException(product.Name, request.Quantity, product.CurrentStock);

            product.DeductStock(request.Quantity);
            await _uow.Products.UpdateAsync(product);

            // Step 2: Create order
            var order = Order.Create(request);
            await _uow.Orders.AddAsync(order);

            // Step 3: Generate invoice
            var invoice = Invoice.FromOrder(order);
            await _uow.Invoices.AddAsync(invoice);

            // Step 4: Update customer stats
            var customer = await _uow.Customers.GetByIdAsync(request.CustomerId);
            customer?.RecordPurchase(order.Total);
            if (customer != null) await _uow.Customers.UpdateAsync(customer);

            // ALL succeed → commit everything at once
            await _uow.CommitAsync();
        }
        catch
        {
            // ANY failure → undo everything
            await _uow.RollbackAsync();
            throw;
        }
    }
}
```

---

## 18. Factory Pattern

**Problem:** You need to create objects, but the exact type depends on runtime conditions (user settings, config, input data).
**Solution:** A factory encapsulates creation logic. Callers ask for an object without knowing how to build it.

```csharp
// What we're creating
public interface IReportExporter
{
    Task<byte[]> ExportAsync(ReportData data);
    string ContentType { get; }
    string FileExtension { get; }
}

public class PdfExporter : IReportExporter
{
    public string ContentType => "application/pdf";
    public string FileExtension => ".pdf";
    public async Task<byte[]> ExportAsync(ReportData data) { /* PDF magic */ return Array.Empty<byte>(); }
}

public class ExcelExporter : IReportExporter
{
    public string ContentType => "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet";
    public string FileExtension => ".xlsx";
    public async Task<byte[]> ExportAsync(ReportData data) { /* Excel magic */ return Array.Empty<byte>(); }
}

public class CsvExporter : IReportExporter
{
    public string ContentType => "text/csv";
    public string FileExtension => ".csv";
    public async Task<byte[]> ExportAsync(ReportData data) { /* CSV magic */ return Array.Empty<byte>(); }
}

// The factory — knows how to create the right exporter
public interface IReportExporterFactory
{
    IReportExporter Create(ExportFormat format);
}

public class ReportExporterFactory : IReportExporterFactory
{
    private readonly IServiceProvider _serviceProvider;

    public ReportExporterFactory(IServiceProvider serviceProvider)
        => _serviceProvider = serviceProvider;

    public IReportExporter Create(ExportFormat format)
    {
        return format switch
        {
            ExportFormat.Pdf   => _serviceProvider.GetRequiredService<PdfExporter>(),
            ExportFormat.Excel => _serviceProvider.GetRequiredService<ExcelExporter>(),
            ExportFormat.Csv   => _serviceProvider.GetRequiredService<CsvExporter>(),
            _ => throw new ArgumentException($"Unsupported export format: {format}")
        };
    }
}

// Usage — caller doesn't know what it's getting, just that it works
public class ReportController : ControllerBase
{
    private readonly IReportService _reportService;
    private readonly IReportExporterFactory _exporterFactory;

    public ReportController(IReportService reportService, IReportExporterFactory exporterFactory)
    {
        _reportService = reportService;
        _exporterFactory = exporterFactory;
    }

    [HttpGet("{id}/export")]
    public async Task<IActionResult> Export(int id, [FromQuery] ExportFormat format)
    {
        var data = await _reportService.GetReportDataAsync(id);
        var exporter = _exporterFactory.Create(format); // Factory picks the right one
        var bytes = await exporter.ExportAsync(data);

        return File(bytes, exporter.ContentType, $"report{exporter.FileExtension}");
    }
}
```

---

## 19. Strategy Pattern

**Problem:** You have multiple algorithms for the same task (sorting, pricing, routing), and you want to swap them at runtime.
**Solution:** Define each algorithm as a separate strategy class behind a common interface.

*(You actually saw this in Open/Closed — the Discount Strategies. Here's another ERP example.)*

```csharp
// Different approval strategies for purchase orders
public interface IApprovalStrategy
{
    Task<ApprovalDecision> EvaluateAsync(PurchaseOrder po);
    string Name { get; }
}

// Small amounts — auto-approve
public class AutoApprovalStrategy : IApprovalStrategy
{
    public string Name => "Auto Approval";
    private const decimal AutoApproveLimit = 1000m;

    public Task<ApprovalDecision> EvaluateAsync(PurchaseOrder po)
    {
        if (po.Total <= AutoApproveLimit)
            return Task.FromResult(ApprovalDecision.Approved("Auto-approved — under threshold"));
        return Task.FromResult(ApprovalDecision.Pending("Amount exceeds auto-approval limit"));
    }
}

// Medium amounts — manager approval
public class ManagerApprovalStrategy : IApprovalStrategy
{
    public string Name => "Manager Approval";
    private readonly IManagerService _managerService;
    private readonly INotificationService _notifications;

    public ManagerApprovalStrategy(IManagerService mgr, INotificationService notif)
    {
        _managerService = mgr;
        _notifications = notif;
    }

    public async Task<ApprovalDecision> EvaluateAsync(PurchaseOrder po)
    {
        var manager = await _managerService.GetDepartmentManagerAsync(po.DepartmentId);
        await _notifications.NotifyApprovalRequiredAsync(manager, po);
        return ApprovalDecision.Pending($"Awaiting approval from {manager.Name}");
    }
}

// Large amounts — CFO + CEO required
public class ExecutiveApprovalStrategy : IApprovalStrategy
{
    public string Name => "Executive Approval";
    private readonly INotificationService _notifications;

    public ExecutiveApprovalStrategy(INotificationService notifications)
        => _notifications = notifications;

    public async Task<ApprovalDecision> EvaluateAsync(PurchaseOrder po)
    {
        await _notifications.NotifyExecutivesAsync(po);
        return ApprovalDecision.Pending("Awaiting executive approval — CFO and CEO required");
    }
}

// Context — selects strategy at runtime based on business rules
public class PurchaseOrderApprovalService
{
    private readonly IEnumerable<(decimal Threshold, IApprovalStrategy Strategy)> _strategies;

    public PurchaseOrderApprovalService(
        AutoApprovalStrategy auto,
        ManagerApprovalStrategy manager,
        ExecutiveApprovalStrategy executive)
    {
        _strategies = new[]
        {
            (1_000m, (IApprovalStrategy)auto),
            (50_000m, (IApprovalStrategy)manager),
            (decimal.MaxValue, (IApprovalStrategy)executive)
        };
    }

    public async Task<ApprovalDecision> ProcessAsync(PurchaseOrder po)
    {
        var strategy = _strategies
            .First(s => po.Total <= s.Threshold)
            .Strategy;

        return await strategy.EvaluateAsync(po);
    }
}
```

---

## 20. Observer Pattern

**Problem:** When something happens (order placed, invoice paid), many different parts of the system need to react. Hardcoding all reactions in one place creates tight coupling.
**Solution:** The event publisher doesn't know who's listening. Observers subscribe and react independently.

```csharp
// The event — what happened
public record InvoicePaidEvent(int InvoiceId, decimal AmountPaid, DateTime PaidAt, string PaidBy);

// Handler interface — anyone who wants to react to this event
public interface IEventHandler<TEvent>
{
    Task HandleAsync(TEvent @event, CancellationToken cancellationToken = default);
}

// Observer 1: Update accounting ledger
public class UpdateLedgerOnInvoicePaid : IEventHandler<InvoicePaidEvent>
{
    private readonly ILedgerService _ledger;
    public UpdateLedgerOnInvoicePaid(ILedgerService ledger) => _ledger = ledger;

    public async Task HandleAsync(InvoicePaidEvent e, CancellationToken ct)
    {
        await _ledger.RecordPaymentAsync(e.InvoiceId, e.AmountPaid, e.PaidAt);
    }
}

// Observer 2: Send receipt to customer
public class SendReceiptOnInvoicePaid : IEventHandler<InvoicePaidEvent>
{
    private readonly IEmailSender _email;
    private readonly IInvoiceRepository _invoices;

    public SendReceiptOnInvoicePaid(IEmailSender email, IInvoiceRepository invoices)
    {
        _email = email;
        _invoices = invoices;
    }

    public async Task HandleAsync(InvoicePaidEvent e, CancellationToken ct)
    {
        var invoice = await _invoices.GetByIdAsync(e.InvoiceId);
        await _email.SendReceiptAsync(invoice!.CustomerEmail, e.AmountPaid);
    }
}

// Observer 3: Update CRM — customer payment history
public class UpdateCrmOnInvoicePaid : IEventHandler<InvoicePaidEvent>
{
    private readonly ICrmService _crm;
    public UpdateCrmOnInvoicePaid(ICrmService crm) => _crm = crm;

    public async Task HandleAsync(InvoicePaidEvent e, CancellationToken ct)
        => await _crm.RecordPaymentAsync(e.InvoiceId, e.AmountPaid);
}

// Event dispatcher — notifies all registered observers
public class EventDispatcher
{
    private readonly IServiceProvider _serviceProvider;
    public EventDispatcher(IServiceProvider serviceProvider) => _serviceProvider = serviceProvider;

    public async Task DispatchAsync<TEvent>(TEvent @event, CancellationToken ct = default)
    {
        var handlers = _serviceProvider.GetServices<IEventHandler<TEvent>>();
        foreach (var handler in handlers)
            await handler.HandleAsync(@event, ct);
    }
}

// Usage — publisher doesn't know about observers
public class InvoiceService
{
    private readonly IInvoiceRepository _repo;
    private readonly EventDispatcher _events;

    public InvoiceService(IInvoiceRepository repo, EventDispatcher events)
    {
        _repo = repo;
        _events = events;
    }

    public async Task MarkAsPaidAsync(int invoiceId, decimal amount, string paidBy)
    {
        var invoice = await _repo.GetByIdAsync(invoiceId)
            ?? throw new NotFoundException($"Invoice {invoiceId} not found.");

        invoice.MarkAsPaid(amount);
        await _repo.UpdateAsync(invoice);

        // Dispatch event — InvoiceService has NO IDEA who's listening
        await _events.DispatchAsync(new InvoicePaidEvent(invoiceId, amount, DateTime.UtcNow, paidBy));
    }
}

// Register in Program.cs
builder.Services.AddScoped<IEventHandler<InvoicePaidEvent>, UpdateLedgerOnInvoicePaid>();
builder.Services.AddScoped<IEventHandler<InvoicePaidEvent>, SendReceiptOnInvoicePaid>();
builder.Services.AddScoped<IEventHandler<InvoicePaidEvent>, UpdateCrmOnInvoicePaid>();
// Adding a new reaction? Just add a new handler and register it. Zero existing code changes.
```

---

## 21. Decorator Pattern

**Problem:** You want to add behavior to an object (logging, caching, validation) without changing its class.
**Solution:** Wrap the original object in a decorator that adds the extra behavior, then delegates to the original.

```csharp
// The core interface
public interface IProductService
{
    Task<Product?> GetByIdAsync(int id);
    Task<IEnumerable<Product>> SearchAsync(string keyword);
}

// Core implementation — pure business logic, no extras
public class ProductService : IProductService
{
    private readonly IProductRepository _repository;
    public ProductService(IProductRepository repository) => _repository = repository;

    public async Task<Product?> GetByIdAsync(int id)
        => await _repository.GetByIdAsync(id);

    public async Task<IEnumerable<Product>> SearchAsync(string keyword)
        => await _repository.SearchAsync(keyword);
}

// Decorator 1: Add caching — wraps ProductService, adds cache layer
public class CachedProductService : IProductService
{
    private readonly IProductService _inner;
    private readonly IMemoryCache _cache;
    private readonly TimeSpan _cacheDuration = TimeSpan.FromMinutes(10);

    public CachedProductService(IProductService inner, IMemoryCache cache)
    {
        _inner = inner;
        _cache = cache;
    }

    public async Task<Product?> GetByIdAsync(int id)
    {
        var key = $"product:{id}";
        if (_cache.TryGetValue(key, out Product? cached))
            return cached;

        var product = await _inner.GetByIdAsync(id); // Delegate to inner
        if (product != null)
            _cache.Set(key, product, _cacheDuration);
        return product;
    }

    public async Task<IEnumerable<Product>> SearchAsync(string keyword)
        => await _inner.SearchAsync(keyword); // No cache for search — delegate directly
}

// Decorator 2: Add logging — wraps whatever came before
public class LoggedProductService : IProductService
{
    private readonly IProductService _inner;
    private readonly ILogger<LoggedProductService> _logger;

    public LoggedProductService(IProductService inner, ILogger<LoggedProductService> logger)
    {
        _inner = inner;
        _logger = logger;
    }

    public async Task<Product?> GetByIdAsync(int id)
    {
        _logger.LogDebug("Fetching product {ProductId}", id);
        var sw = Stopwatch.StartNew();
        var result = await _inner.GetByIdAsync(id);
        sw.Stop();
        _logger.LogDebug("Fetched product {ProductId} in {ElapsedMs}ms — Found: {Found}",
            id, sw.ElapsedMilliseconds, result != null);
        return result;
    }

    public async Task<IEnumerable<Product>> SearchAsync(string keyword)
    {
        _logger.LogDebug("Searching products for '{Keyword}'", keyword);
        var results = (await _inner.SearchAsync(keyword)).ToList();
        _logger.LogDebug("Search returned {Count} products for '{Keyword}'", results.Count, keyword);
        return results;
    }
}

// Manual wiring — decorators stack like onion layers
// Request → LoggedProductService → CachedProductService → ProductService
builder.Services.AddScoped<IProductService>(sp =>
{
    var repo = sp.GetRequiredService<IProductRepository>();
    var cache = sp.GetRequiredService<IMemoryCache>();
    var logger = sp.GetRequiredService<ILogger<LoggedProductService>>();

    IProductService service = new ProductService(repo);          // Core
    service = new CachedProductService(service, cache);          // Wrap with cache
    service = new LoggedProductService(service, logger);         // Wrap with logging
    return service;
});
// Or use Scrutor library for cleaner decorator registration
```

---

## 22. Builder Pattern

**Problem:** Creating a complex object requires many parameters, some optional. Constructors with 12 parameters are unreadable and error-prone.
**Solution:** A builder constructs the object step by step, making the creation readable and explicit.

```csharp
// The complex object
public class Report
{
    public string Title { get; private set; } = string.Empty;
    public DateRange Period { get; private set; } = DateRange.ThisMonth;
    public IEnumerable<string> Departments { get; private set; } = Enumerable.Empty<string>();
    public ReportFormat Format { get; private set; } = ReportFormat.Pdf;
    public bool IncludeCharts { get; private set; } = true;
    public bool IncludeSummary { get; private set; } = true;
    public string? RecipientEmail { get; private set; }
    public bool AutoSend { get; private set; } = false;
    public int MaxRows { get; private set; } = 1000;

    private Report() { } // Force use of builder

    // Fluent Builder
    public class Builder
    {
        private readonly Report _report = new();

        public Builder WithTitle(string title)
        {
            _report.Title = title;
            return this; // Return this for method chaining
        }

        public Builder ForPeriod(DateRange period)
        {
            _report.Period = period;
            return this;
        }

        public Builder ForDepartments(params string[] departments)
        {
            _report.Departments = departments;
            return this;
        }

        public Builder InFormat(ReportFormat format)
        {
            _report.Format = format;
            return this;
        }

        public Builder WithCharts(bool include = true)
        {
            _report.IncludeCharts = include;
            return this;
        }

        public Builder SendTo(string email)
        {
            _report.RecipientEmail = email;
            _report.AutoSend = true;
            return this;
        }

        public Builder LimitTo(int maxRows)
        {
            _report.MaxRows = maxRows;
            return this;
        }

        public Report Build()
        {
            // Validate before returning
            if (string.IsNullOrWhiteSpace(_report.Title))
                throw new InvalidOperationException("Report must have a title.");
            return _report;
        }
    }
}

// Usage — reads like a sentence
var quarterlyReport = new Report.Builder()
    .WithTitle("Q4 Financial Summary")
    .ForPeriod(DateRange.LastQuarter)
    .ForDepartments("Finance", "Operations", "Sales")
    .InFormat(ReportFormat.Excel)
    .WithCharts()
    .SendTo("cfo@company.com")
    .LimitTo(5000)
    .Build();

// Much clearer than:
// new Report("Q4 Financial Summary", DateRange.LastQuarter, new[]{"Finance","Operations","Sales"},
//            ReportFormat.Excel, true, true, "cfo@company.com", true, 5000)
```

---

## 23. Singleton Pattern

**Problem:** Some objects should exist only once in the application (configuration reader, connection pool, cache).
**Solution:** Ensure only one instance is ever created.

```csharp
// ❌ BAD — Rolling your own Singleton in C# (thread-safety nightmares)
public class LegacySingleton
{
    private static LegacySingleton? _instance;
    // Thread-unsafe! Two threads could both pass the null check simultaneously
    public static LegacySingleton Instance => _instance ??= new LegacySingleton();
}

// ✅ GOOD — Let ASP.NET Core's DI handle it (the modern approach)
// AddSingleton in Program.cs IS the Singleton pattern, properly thread-safe:
builder.Services.AddSingleton<IErpConfiguration, ErpConfiguration>();
builder.Services.AddSingleton<IExchangeRateCache, InMemoryExchangeRateCache>();

// If you truly need a hand-rolled Singleton (outside DI context):
public sealed class AuditTrailSettings
{
    // Lazy<T> is thread-safe — guaranteed single initialization
    private static readonly Lazy<AuditTrailSettings> _instance
        = new(() => new AuditTrailSettings());

    public static AuditTrailSettings Instance => _instance.Value;

    private AuditTrailSettings()
    {
        // Load from config file, etc.
        EnabledModules = new[] { "Finance", "HR", "Inventory" };
        RetentionDays = 365;
    }

    public IReadOnlyList<string> EnabledModules { get; }
    public int RetentionDays { get; }
}

// ⚠️ Singleton pitfalls in ERP:
// 1. Don't hold DbContext as Singleton — it's Scoped
// 2. Don't hold request-specific data in Singletons — thread safety issues
// 3. Singletons in tests are shared between test cases — can cause test pollution
```

---
---

# PART 4 — THE BIG PICTURE

---

## 24. How It All Connects in Program.cs & ERP

Everything you've learned flows into `Program.cs`. Here's how each concept maps to real code:

```
OOP Concept           → Where it appears in ERP
─────────────────────────────────────────────────────────────
Encapsulation         → Domain models (Invoice, Order, Employee)
Abstraction           → Interfaces (IOrderService, IRepository<T>)
Inheritance           → BaseRepository<T>, BaseController, Employee hierarchy
Polymorphism          → IPaymentProcessor list, ITaxCalculator, IDiscountStrategy
Composition           → Services composed from injected dependencies
Interfaces            → Every service registered in DI container
Value/Ref Types       → Money struct, DTOs as records, entities as classes

SOLID Principle       → Where it appears in ERP
─────────────────────────────────────────────────────────────
Single Responsibility → One service per business domain (OrderService, InvoiceService)
Open/Closed           → IDiscountStrategy, ITaxCalculator — add without modifying
Liskov Substitution   → All IPaymentProcessor implementations are true substitutes
Interface Segregation → IEmployee, ISalariedEmployee, IManager — small, honest contracts
Dependency Inversion  → All services depend on interfaces, wired in Program.cs

Design Pattern        → Where it appears in ERP
─────────────────────────────────────────────────────────────
Repository            → IOrderRepository, IProductRepository, IInvoiceRepository
Unit of Work          → IUnitOfWork — wraps all repos in one transaction
Factory               → IReportExporterFactory, IPaymentProcessorFactory
Strategy              → IApprovalStrategy, IDiscountStrategy, ITaxCalculator
Observer              → Domain events (InvoicePaid, OrderShipped, StockLow)
Decorator             → Caching + Logging wrapped around IProductService
Builder               → ReportBuilder, QueryBuilder, EmailBuilder
Singleton             → AddSingleton in DI — ExchangeRateCache, AppSettings
```

### The Grand Program.cs Picture

```csharp
var builder = WebApplication.CreateBuilder(args);

// ── DEPENDENCY INVERSION in action ──────────────────────────────────────────
// Register abstractions → concrete implementations
// (Everything depends on interfaces, not classes)

// Repositories (Repository Pattern)
builder.Services.AddScoped<IOrderRepository, SqlOrderRepository>();
builder.Services.AddScoped<IProductRepository, SqlProductRepository>();
builder.Services.AddScoped<IInvoiceRepository, SqlInvoiceRepository>();

// Unit of Work (wraps all repositories in a transaction)
builder.Services.AddScoped<IUnitOfWork, UnitOfWork>();

// Domain Services (Single Responsibility — one per domain)
builder.Services.AddScoped<IOrderService, OrderService>();
builder.Services.AddScoped<IInventoryService, InventoryService>();
builder.Services.AddScoped<IInvoiceService, InvoiceService>();

// Strategies (Open/Closed — add new strategies without changing services)
builder.Services.AddScoped<IDiscountStrategy, SeasonalDiscount>();
builder.Services.AddScoped<IDiscountStrategy, BulkDiscount>();
builder.Services.AddScoped<IDiscountStrategy, EmployeeDiscount>();

// Factories (create objects at runtime based on conditions)
builder.Services.AddScoped<IReportExporterFactory, ReportExporterFactory>();
builder.Services.AddTransient<PdfExporter>();
builder.Services.AddTransient<ExcelExporter>();

// Singletons (one per application lifetime)
builder.Services.AddSingleton<IExchangeRateCache, InMemoryExchangeRateCache>();
builder.Services.AddSingleton<EventDispatcher>();

// Observers (registered so EventDispatcher can find them — Observer Pattern)
builder.Services.AddScoped<IEventHandler<InvoicePaidEvent>, UpdateLedgerOnInvoicePaid>();
builder.Services.AddScoped<IEventHandler<InvoicePaidEvent>, SendReceiptOnInvoicePaid>();

// Decorated services (Decorator Pattern — logging wraps caching wraps the real service)
builder.Services.AddScoped<IProductService>(sp =>
{
    IProductService svc = new ProductService(sp.GetRequiredService<IProductRepository>());
    svc = new CachedProductService(svc, sp.GetRequiredService<IMemoryCache>());
    svc = new LoggedProductService(svc, sp.GetRequiredService<ILogger<LoggedProductService>>());
    return svc;
});

var app = builder.Build();
// Now every controller that asks for IOrderService gets OrderService.
// Swap SqlOrderRepository for MongoOrderRepository? Change ONE line above.
// Add a new discount? Add ONE class and ONE registration. Nothing else changes.
// This is what SOLID + Patterns + OOP look like working together.
```

---

## 🎯 Final Mental Model

Think of your ERP like a well-run hospital:

| Hospital | ERP |
|---|---|
| Doctors, nurses, admins (roles) | Classes implementing interfaces |
| Medical board rules (contracts) | Interfaces |
| Patient records system (one place) | Repository Pattern |
| A surgery has many steps that must all complete | Unit of Work |
| Any doctor can use any defibrillator | Polymorphism |
| Doctor doesn't wire their own stethoscope | Dependency Injection |
| Adding a new specialist doesn't change existing departments | Open/Closed |
| A surgeon doesn't also clean the floors | Single Responsibility |
| Patient forms only ask relevant questions | Interface Segregation |
| "Doctor" can be replaced by any qualified doctor | Liskov Substitution |

---

*This guide covers OOP Deep Concepts, all 5 SOLID Principles, and 8 essential Design Patterns — all woven together in the context of building a real ERP system in C# ASP.NET Core.*
