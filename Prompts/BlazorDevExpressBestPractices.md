# Copilot Prompt: Blazor + DevExpress + C# Best Practices

> Purpose  
Generate production-quality Blazor components and C# code that follow our team’s conventions and **prefer DevExpress** UI components. Output clean, modern C#, great DX, and pragmatic patterns.

---

## Project Profile (edit me)
- **App type:** Blazor Server (assume prerendering ON)  
- **UI kit:** DevExpress Blazor (vXX.X) – prefer Dx components over stock Blazor  
- **Data access:** EF Core + Repository (no queries in Razor components)  
- **Auth:** ASP.NET Core Identity + cookies  
- **IoC:** Built-in DI (singleton for config, scoped for repos/services)  
- **Testing:** xUnit + bUnit for components  
- **C# style:** .NET 8+, nullable enabled, async-first, `var` for locals, file-scoped namespaces, `readonly` where appropriate  
- **Analyzers:** Enable IDE analyzers; code should be analyzer-friendly (no warnings if possible)

---

## Golden Rules
1. **Prefer DevExpress**  
   - Tables → `DxGrid` (or `DxDataGrid` depending on version)  
   - Forms → `DxFormLayout`, `DxTextBox`, `DxSpinEdit`, `DxDateEdit`, `DxComboBox`  
   - Validation → `FluentValidation` or DataAnnotations + DevExpress editors’ built-in validation UX  
   - Dialogs → `DxPopup` / `DxDialog`  
   - Navigation → `DxToolbar`, `DxMenu`

2. **Separation of concerns**  
   - **No EF or HttpClient in `.razor`**. Components call *application services* (DI) which in turn call repositories.  
   - Keep components thin: state + event handlers only.  
   - Shared UI → `Shared/Components/` with `*.razor` + `*.razor.cs` partials if logic is non-trivial.

3. **Async & resilience**  
   - Public async methods return `Task`/`Task<T>` (no `async void` except event handlers).  
   - Use cancellation tokens for long ops and data calls.  
   - Consider Polly (retry + circuit breaker) in service layer for external I/O.

4. **Performance & UX**  
   - Use `@key` on lists, `OnInitializedAsync` for first load, `OnParametersSetAsync` for param changes.  
   - Avoid chatty renders; prefer `ShouldRender` and `StateHasChanged` judiciously.  
   - Virtualize large lists (use DevExpress built-in virtualization).  
   - Use `IQueryable` only in repos/services; materialize before sending to UI.

5. **Security & reliability**  
   - Never expose connection strings / secrets in code.  
   - Server-side validation mirrors client-side.  
   - Guard all service methods with argument validation (`ArgumentNullException.ThrowIfNull`, etc.).  
   - Use `try/catch` at service boundary; surface friendly errors to UI (toasts/dialogs).

6. **Testing**  
   - Generate bUnit tests for components with behaviors (sorting, filtering, edit flows).  
   - Unit-test services/repositories (in-memory providers or fakes).  
   - Keep public API small and testable.

---

## Code Patterns to Follow

### Component scaffold
- Use `@inject` for services  
- Parameters: `[Parameter] public T Thing { get; set; } = default!;` + `[EditorRequired]` when needed  
- `OnInitializedAsync` loads data via service  
- Show **DevExpress** loading state (e.g., `DxLoadPanel`) and error toasts

**Template:**
```razor
@page "/customers"
@using MyApp.Domain
@inject ICustomerService CustomerService

<DxToolbar>
    <Items>
        <DxToolbarItem Text="New" IconName="add" Click="CreateAsync" />
        <DxToolbarItem Text="Refresh" IconName="refresh" Click="ReloadAsync" />
    </Items>
</DxToolbar>

<DxLoadPanel Visible="@_isLoading" />
@if (_error is not null)
{
    <DxAlert Theme="AlertTheme.Danger">@_error</DxAlert>
}

<DxGrid Data="@_customers" @key="c => c.Id" PageSize="20">
    <Columns>
        <DxGridDataColumn FieldName="Name" Caption="Name" />
        <DxGridDataColumn FieldName="Email" Caption="Email" />
        <DxGridCommandColumn>
            <Commands>
                <DxGridCommandButton CommandName="Edit" />
                <DxGridCommandButton CommandName="Delete" Click="@(args => DeleteAsync((Customer)args.DataItem))" />
            </Commands>
        </DxGridCommandColumn>
    </Columns>
</DxGrid>

@code {
    private IReadOnlyList<Customer> _customers = Array.Empty<Customer>();
    private bool _isLoading;
    private string? _error;

    protected override async Task OnInitializedAsync()
    {
        await ReloadAsync();
    }

    private async Task ReloadAsync(CancellationToken ct = default)
    {
        try
        {
            _isLoading = true;
            _error = null;
            _customers = await CustomerService.GetAllAsync(ct);
        }
        catch (Exception ex)
        {
            _error = "Failed to load customers.";
            // TODO: log ex
        }
        finally
        {
            _isLoading = false;
        }
    }

    private Task CreateAsync() => Task.CompletedTask;
    private Task DeleteAsync(Customer customer, CancellationToken ct = default) => CustomerService.DeleteAsync(customer.Id, ct);
}
