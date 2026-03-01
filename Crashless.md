# Crashes Happen. Let's Make Them Happen Less.

## Your Practical Guide to Building Stable, Resilient .NET MAUI Applications

Crashes happen. That's not pessimism—it's reality. But the difference between a frustrating app and a great one isn't zero crashes; it's how quickly you find them, how well you understand them, and how systematically you prevent them. This guide is a practical playbook for building stable, resilient .NET MAUI applications.

We'll cover the most common causes of crashes and ANRs, how to build a comprehensive observability layer, what to do when you inherit a burning app, and how to prevent recurring regressions.

> **Version note:** .NET MAUI, Native AOT, trimming behavior, and third-party SDKs evolve quickly. Verify platform-specific setup and API details against the latest official docs/release notes before shipping.

## Stability Playbook (One-Page Mental Model)

1. **Detect fast** — global handlers + crash monitoring + release health dashboards.
2. **Triage smart** — prioritize by affected users and severity, not raw event count alone.
3. **Fix safely** — ship hotfixes on a stabilization branch with rapid cadence.
4. **Prevent repeats** — coding standards, CI quality gates, and postmortems.

---

## Table of Contents

1. [Common Causes of Crashes and ANRs in .NET MAUI](#1-common-causes-of-crashes-and-anrs-in-net-maui)
2. [Building a Global Safety Net](#2-building-a-global-safety-net)
3. [Observability and Monitoring in Production](#3-observability-and-monitoring-in-production)
4. [Key Metrics You Should Be Tracking](#4-key-metrics-you-should-be-tracking)
5. [Diagnostic Techniques and Tools](#5-diagnostic-techniques-and-tools)
6. [Triage: Inheriting a Broken App — Where to Start](#6-triage-inheriting-a-broken-app--where-to-start)
7. [Prevention: Coding Patterns for Resilient MAUI Apps](#7-prevention-coding-patterns-for-resilient-maui-apps)
8. [Trimming and AOT: The Silent Crash Factory](#8-trimming-and-aot-the-silent-crash-factory)
9. [Testing Strategies That Catch Crashes Before Users Do](#9-testing-strategies-that-catch-crashes-before-users-do)
10. [Building a Culture of Stability](#10-building-a-culture-of-stability)
11. [Actionable Checklist](#11-actionable-checklist)

---

## 1. Common Causes of Crashes and ANRs in .NET MAUI

Before you can fix crashes, you need to understand why they happen. Here are the most frequent offenders in MAUI apps.

### Unhandled Exceptions

The number one cause of crashes: exceptions that nobody catches. In MAUI, exceptions can originate from managed .NET code, platform-native code, or somewhere in between—and each requires its own handling strategy.

A common example is an API call that fails without error handling, crashing the entire app:

```csharp
// ❌ CRASH: Network failure takes down the whole app
public partial class OrdersViewModel : ObservableObject
{
    private readonly HttpClient _httpClient;

    public OrdersViewModel(HttpClient httpClient)
    {
        _httpClient = httpClient;
    }

    [ObservableProperty]
    private ObservableCollection<Order> _orders = new();

    [RelayCommand]
    async Task LoadOrders(CancellationToken ct)
    {
        var response = await _httpClient.GetAsync("/api/orders", ct);
        var data = await response.Content.ReadFromJsonAsync<List<Order>>(cancellationToken: ct);
        Orders = new ObservableCollection<Order>(data!);
    }
}

// ✅ SAFE: Handle the failure gracefully
public partial class OrdersViewModel : ObservableObject
{
    private readonly HttpClient _httpClient;
    private readonly ILogger<OrdersViewModel> _logger;

    public OrdersViewModel(HttpClient httpClient, ILogger<OrdersViewModel> logger)
    {
        _httpClient = httpClient;
        _logger = logger;
    }

    [ObservableProperty]
    private ObservableCollection<Order> _orders = new();

    [ObservableProperty]
    private string? _errorMessage;

    [RelayCommand]
    async Task LoadOrders(CancellationToken ct)
    {
        try
        {
            var response = await _httpClient.GetAsync("/api/orders", ct);
            response.EnsureSuccessStatusCode();

            var data = await response.Content.ReadFromJsonAsync<List<Order>>(cancellationToken: ct);
            Orders = new ObservableCollection<Order>(data ?? []);
            ErrorMessage = null;
        }
        catch (OperationCanceledException)
        {
            // Expected — user navigated away or request timed out
        }
        catch (Exception ex)
        {
            ErrorMessage = Connectivity.NetworkAccess != NetworkAccess.Internet
                ? "No internet connection. Check your network and try again."
                : "Could not load orders. Pull to refresh.";

            _logger.LogError(ex, "Failed to load orders");
        }
    }
}
```

Another frequent offender: uninitialized collections causing null references during data binding:

```csharp
// ❌ CRASH: Items is null when the page loads and XAML tries to bind to it
public ObservableCollection<Item> Items { get; set; }

// ✅ SAFE: Always initialize collections and properties with defaults
public ObservableCollection<Item> Items { get; set; } = new();
```

### Main Thread Blocking (ANRs)

ANR stands for "Application Not Responding." On Android, the system may show an ANR dialog if the main thread is blocked long enough (commonly around ~5 seconds for input-related stalls). On iOS, watchdog mechanisms can terminate your app if launch or main-thread responsiveness exceeds acceptable limits.

```csharp
// ❌ BAD: Blocking the UI thread with .Result
void OnButtonClicked(object sender, EventArgs e)
{
    var data = httpClient.GetStringAsync("https://api.example.com/data").Result;
    Label.Text = data;
}

// ✅ GOOD: Use a command bound from XAML instead of a code-behind event handler
[RelayCommand]
async Task LoadData(CancellationToken ct)
{
    try
    {
        var data = await _httpClient.GetStringAsync("https://api.example.com/data", ct);
        LabelText = data;
    }
    catch (OperationCanceledException)
    {
        // Expected
    }
    catch (Exception ex)
    {
        LabelText = "Failed to load data.";
        _logger.LogError(ex, "API call failed");
    }
}
```

> **⚠️ A note about `async void`:** You’ll see `async void` in many MAUI tutorials and in older codebases. In practice, **`async void` is almost always a mistake** — it can’t be awaited, caller-side exception handling is impossible, and testability suffers badly. The only legitimate place for `async void` is framework-mandated event handlers, and even then you should wrap and delegate to an `async Task` method immediately. Prefer `[RelayCommand]` with `async Task` for user-triggered flows.

### Async/Await Pitfalls

Fire-and-forget async calls are a silent killer.

```csharp
// ❌ DANGEROUS: Fire-and-forget swallows exceptions
void OnAppearing()
{
    LoadDataAsync(); // No await — exception can be lost
}
```

Use `SafeFireAndForget` (e.g., AsyncAwaitBestPractices) so exceptions are not swallowed:

```csharp
// ✅ SAFE: Fire-and-forget with explicit error handling
protected override void OnAppearing()
{
    base.OnAppearing();
    LoadDataSafe().SafeFireAndForget(ex =>
    {
        _logger.LogError(ex, "Failed to load data on appearing");
    });
}

async Task LoadDataSafe()
{
    await LoadDataAsync();
}
```

Another classic: calling `.Result` or `.Wait()` on a task from the UI thread, causing deadlocks.

```csharp
// ❌ DEADLOCK RISK
var result = SomeAsyncMethod().Result;

// ✅ SAFE
var result = await SomeAsyncMethod();
```

For a deeper dive on eliminating `async void`, see [Removing async void](https://johnthiriet.com/removing-async-void/).

### Platform-Specific Gotchas

MAUI is cross-platform, but platform behavior differs sharply.

**Android**
- Missing/revoked runtime permissions
- `Java.Lang.IllegalStateException` from lifecycle/fragment state issues
- Background execution restrictions killing services

**iOS**
- Watchdog termination on slow startup or blocked main thread
- Hard crash when touching UI from background threads
- Memory pressure terminations that can look like crashes in analytics

Always marshal UI work to main thread:

```csharp
await Task.Run(async () =>
{
    var result = await _heavyComputation.RunAsync();

    MainThread.BeginInvokeOnMainThread(() =>
    {
        StatusLabel.Text = $"Result: {result}";
    });
});
```

Permission checks should include runtime + manifest/plist declarations.

```csharp
async Task TakePhotoAsync()
{
    var status = await Permissions.CheckStatusAsync<Permissions.Camera>();

    if (status != PermissionStatus.Granted)
        status = await Permissions.RequestAsync<Permissions.Camera>();

    if (status != PermissionStatus.Granted)
    {
        await Shell.Current.DisplayAlert("Permission Denied",
            "Camera permission is required to take photos.", "OK");
        return;
    }

    var photo = await MediaPicker.Default.CapturePhotoAsync();
}
```

**Android** (`Platforms/Android/AndroidManifest.xml`):
```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-feature android:name="android.hardware.camera" android:required="false" />
```

**iOS** (`Platforms/iOS/Info.plist`):
```xml
<key>NSCameraUsageDescription</key>
<string>This app needs camera access to take photos.</string>
```

If iOS usage description keys are missing, permission requests can terminate the app.

### Memory Pressure and Leaks

MAUI leaks often come from event subscriptions, long-lived references, images, and undisposed native resources.

```csharp
// ❌ LEAK: Subscribe without unsubscribe
public partial class MyPage : ContentPage
{
    private readonly ISensorService _sensorService;

    protected override void OnAppearing()
    {
        base.OnAppearing();
        _sensorService.ReadingChanged += OnSensorReadingChanged;
    }

    // ✅ FIX
    protected override void OnDisappearing()
    {
        base.OnDisappearing();
        _sensorService.ReadingChanged -= OnSensorReadingChanged;
    }

    private void OnSensorReadingChanged(object? sender, SensorReading e)
    {
        // Update UI
    }
}
```

Use `WeakReferenceMessenger` to reduce retention risk (still unregister intentionally when lifecycle ends):

```csharp
public sealed class DataUpdatedMessage : ValueChangedMessage<string>
{
    public DataUpdatedMessage(string value) : base(value) { }
}

WeakReferenceMessenger.Default.Register<DataUpdatedMessage>(this, (recipient, message) =>
{
    // Handle update
});

WeakReferenceMessenger.Default.Unregister<DataUpdatedMessage>(this);
```

If a custom view owns expensive native resources, disconnect handlers during teardown where appropriate:

```csharp
protected override void OnDisappearing()
{
    base.OnDisappearing();
    (MyCustomMapView as IView)?.Handler?.DisconnectHandler();
}
```

### Navigation and Binding Race Conditions

```csharp
// ❌ CRASH RISK: no cancellation, user navigates away
protected override void OnAppearing()
{
    base.OnAppearing();
    _ = LoadDataUnsafe();
}

async Task LoadDataUnsafe()
{
    var data = await _apiService.GetDataAsync();
    ViewModel.Items = data; // page may be gone
}
```

```csharp
// ✅ SAFE: lifecycle cancellation
private CancellationTokenSource? _cts;

protected override void OnAppearing()
{
    base.OnAppearing();
    _cts = new CancellationTokenSource();
    _ = LoadDataSafe(_cts.Token);
}

protected override void OnDisappearing()
{
    base.OnDisappearing();
    _cts?.Cancel();
    _cts?.Dispose();
    _cts = null;
}

async Task LoadDataSafe(CancellationToken token)
{
    try
    {
        var data = await _apiService.GetDataAsync(token);
        if (!token.IsCancellationRequested)
            ViewModel.Items = data;
    }
    catch (OperationCanceledException)
    {
        // expected on navigation
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "LoadData failed");
    }
}
```

---

## 2. Building a Global Safety Net

You can’t catch every exception at the call site. You need a global last line of defense.

> **Important:** Global handlers are telemetry hooks, not recovery primitives. After fatal exceptions, process termination may still occur (and often should).

### Register global handlers in startup

```csharp
public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();

        builder
            .UseMauiApp<App>()
            .Services.AddSingleton<ICrashReporter, SentryCrashReporter>();

        AppDomain.CurrentDomain.UnhandledException += (_, args) =>
        {
            var ex = args.ExceptionObject as Exception;
            CrashReporterProxy.Current?.TrackCrash(ex ?? new Exception("Unknown fatal exception"),
                "AppDomain.UnhandledException");
        };

        TaskScheduler.UnobservedTaskException += (_, args) =>
        {
            CrashReporterProxy.Current?.TrackCrash(args.Exception,
                "TaskScheduler.UnobservedTaskException");
            args.SetObserved();
        };

#if ANDROID
        Android.Runtime.AndroidEnvironment.UnhandledExceptionRaiser += (_, args) =>
        {
            CrashReporterProxy.Current?.TrackCrash(args.Exception,
                "AndroidEnvironment.UnhandledExceptionRaiser");
            // Avoid forcing Handled=true unless you fully understand consequences.
        };
#endif

#if IOS
        ObjCRuntime.Runtime.MarshalManagedException += (_, args) =>
        {
            CrashReporterProxy.Current?.TrackCrash(args.Exception,
                "ObjCRuntime.Runtime.MarshalManagedException");
        };
#endif

        return builder.Build();
    }
}
```

Initialize the proxy from DI once app is ready:

```csharp
public partial class App : Application
{
    public App(ICrashReporter crashReporter)
    {
        InitializeComponent();
        CrashReporterProxy.Current = crashReporter;

        MainPage = new AppShell();
    }
}

public static class CrashReporterProxy
{
    public static ICrashReporter? Current { get; set; }
}
```

### Crash reporter abstraction

```csharp
public interface ICrashReporter
{
    void TrackCrash(Exception ex, string source);
    void TrackEvent(string eventName, Dictionary<string, string>? properties = null);
    void SetUserId(string userId);
}
```

Example Sentry-backed implementation:

```csharp
public sealed class SentryCrashReporter : ICrashReporter
{
    private readonly ILogger<SentryCrashReporter> _logger;

    public SentryCrashReporter(ILogger<SentryCrashReporter> logger)
    {
        _logger = logger;
    }

    public void TrackCrash(Exception ex, string source)
    {
        _logger.LogError(ex, "Crash captured from {Source}", source);

        try
        {
            SentrySdk.WithScope(scope =>
            {
                scope.SetTag("crash_source", source);
                SentrySdk.CaptureException(ex);
            });
        }
        catch (Exception reportingEx)
        {
            _logger.LogWarning(reportingEx, "Failed to report crash to Sentry");
        }
    }

    public void TrackEvent(string eventName, Dictionary<string, string>? properties = null)
    {
        SentrySdk.AddBreadcrumb(eventName, data: properties);
    }

    public void SetUserId(string userId)
    {
        SentrySdk.ConfigureScope(scope => scope.User = new SentryUser { Id = userId });
    }
}
```

---

## 3. Observability and Monitoring in Production

Global handlers are step one. Production observability is step two.

### Choosing a crash tool

Two common choices for MAUI teams are Firebase Crashlytics and Sentry.

#### Firebase Crashlytics

**Strengths**
- Excellent Android integration
- Fast crash visibility
- Good grouping
- Strong Firebase ecosystem fit

**MAUI caveat**
- Integrations are often community bindings/plugins; setup/API may vary by package version.

```csharp
// Illustrative only — verify plugin APIs/docs
public class FirebaseCrashReporter : ICrashReporter
{
    private readonly IFirebaseCrashlytics _crashlytics;

    public FirebaseCrashReporter(IFirebaseCrashlytics crashlytics)
    {
        _crashlytics = crashlytics;
    }

    public void TrackCrash(Exception ex, string source)
    {
        _crashlytics.SetCustomKey("crash_source", source);
        _crashlytics.RecordException(ex);
    }

    public void TrackEvent(string eventName, Dictionary<string, string>? properties = null)
    {
        _crashlytics.Log(eventName);
    }

    public void SetUserId(string userId)
    {
        _crashlytics.SetUserId(userId);
    }
}
```

#### Sentry

**Strengths**
- Official .NET/MAUI support
- Rich context + breadcrumbs
- Good developer workflow for triage and suspect commits

```csharp
public static MauiApp CreateMauiApp()
{
    var builder = MauiApp.CreateBuilder();

    builder
        .UseMauiApp<App>()
        .UseSentry(options =>
        {
            options.Dsn = "https://your-dsn@sentry.io/project-id";
            options.Debug = false;
            options.TracesSampleRate = 0.2;
            options.ProfilesSampleRate = 0.2;
            options.AutoSessionTracking = true;
            options.IsGlobalModeEnabled = true;
#if DEBUG
            options.Environment = "development";
#else
            options.Environment = "production";
#endif
            // options.AttachScreenshot = true; // Enable only after privacy review.
        });

    return builder.Build();
}
```

### Privacy, security, and PII hygiene (non-optional)

Before enabling screenshots, breadcrumbs, user IDs, or request payload capture:
- Define a **PII policy** (what is allowed / forbidden).
- Redact tokens, emails, names, phone numbers, addresses, auth headers, full URLs with query params.
- Hash stable IDs where possible.
- Ensure legal/compliance review where required (GDPR/CCPA/etc.).
- Document retention policy and data access controls.

### Symbol files for readable stack traces

To symbolicate production crashes correctly, archive/upload symbols for every release:
- **Android:** mapping files (R8/ProGuard) + native symbols if relevant
- **iOS:** dSYM
- **.NET:** keep matching PDB/symbol artifacts for shipped binaries

Automate this in CI/CD (do not rely on manual uploads).

---

## 4. Key Metrics You Should Be Tracking

Track metrics that map directly to user pain and operational response:

1. **Crash-free users %**
2. **Crash-free sessions %**
3. **ANR rate / responsiveness regressions**
4. **Startup performance (p50/p95 cold start)**
5. **Top crashes by affected users**
6. **Top crashes by event volume**
7. **MTTR (mean time to recovery) for high-severity crash regressions**

### Practical targets (example ranges)

Use these as starting points; tune by app category and risk tolerance:
- Crash-free users: **≥ 99.5%** baseline target
- Crash-free sessions: **≥ 99.9%** often reasonable target
- Startup p95: define budget per device tier (track trend more than absolute one-off values)
- MTTR for critical regressions: set a strict operational SLO (e.g., fix/hotfix within days, not weeks)

### Alerting policy

Set alerts for:
- sudden drop in crash-free users,
- newly introduced crash signature after release,
- ANR regression on specific OS/device cohorts.

### Useful runtime tags

```csharp
SentrySdk.ConfigureScope(scope =>
{
    scope.SetTag("device_model", DeviceInfo.Model);
    scope.SetTag("device_manufacturer", DeviceInfo.Manufacturer);
    scope.SetTag("os_version", DeviceInfo.VersionString);
    scope.SetTag("app_theme", Application.Current?.RequestedTheme.ToString() ?? "Unknown");
    scope.SetTag("connectivity", Connectivity.NetworkAccess.ToString());
    scope.SetTag("app_version", AppInfo.VersionString);
    scope.SetTag("app_build", AppInfo.BuildString);
});
```

> For detailed memory diagnostics, use platform-specific APIs/services rather than relying on high-level MAUI abstractions.

---

## 5. Diagnostic Techniques and Tools

### Read stack traces like a detective

For each crash:
1. Confirm app version/build.
2. Verify symbolication quality.
3. Find first app-owned frame.
4. Reconstruct user flow from breadcrumbs.
5. Cluster by device/OS/network to isolate environment patterns.

### Source Link and symbol strategy

Enable Source Link and define a symbol strategy so traces map back to exact source revision.
Keep symbol artifacts for every shipped build in CI storage.

### Platform tools

- **Android:** `adb logcat`, ANR traces, StrictMode/dev settings in debug.
- **iOS:** Xcode devices logs, crash organizer, Instruments (Leaks/Allocations/Time Profiler).

### Debug diagnostics page (internal only)

Useful for reproducing failures quickly—never expose publicly.

```csharp
#if DEBUG
public ContentPage BuildDiagnosticsPage()
{
    return new ContentPage
    {
        Content = new VerticalStackLayout
        {
            Children =
            {
                new Button
                {
                    Text = "Throw Test Exception (DEBUG ONLY)",
                    Command = new Command(() => throw new InvalidOperationException("Test crash"))
                },
                new Button
                {
                    Text = "Simulate UI Stall (DEBUG ONLY, 5s)",
                    Command = new Command(() => Thread.Sleep(5000))
                }
            }
        }
    };
}
#endif
```

Also gate this page behind a developer toggle or hidden gesture even in debug distributions.

---

## 6. Triage: Inheriting a Broken App — Where to Start

When inheriting an app with frequent crashes:

### Week 1: Stabilize visibility
- Integrate crash monitoring immediately.
- Upload symbols and validate symbolication.
- Add breadcrumbs for navigation, API calls, and lifecycle events.
- Baseline crash-free users/sessions and top crash groups.

### Week 2: Stop the bleeding
- Create a **stabilization branch**.
- Freeze non-critical feature work.
- Fix top crashes by **affected users** first.
- Ship hotfixes on tight cadence (e.g., every 24–72h while severe issues remain).

### Week 3+: Prevent regressions
- Add defensive coding wrappers for commands/navigation.
- Add regression tests for known crash signatures.
- Add CI release-build checks (trim/AOT/signing/symbol upload).
- Conduct short postmortems for top incidents.

---

## 7. Prevention: Coding Patterns for Resilient MAUI Apps

### Busy-state execution wrapper

```csharp
public abstract partial class BaseViewModel : ObservableObject
{
    [ObservableProperty]
    private bool _isBusy;

    [ObservableProperty]
    private string? _errorMessage;

    protected readonly ILogger Logger;

    protected BaseViewModel(ILogger logger)
    {
        Logger = logger;
    }

    protected async Task ExecuteBusyAsync(Func<CancellationToken, Task> action, CancellationToken ct)
    {
        if (IsBusy) return;

        try
        {
            IsBusy = true;
            ErrorMessage = null;
            await action(ct);
        }
        catch (OperationCanceledException)
        {
            // expected
        }
        catch (Exception ex)
        {
            ErrorMessage = "Something went wrong. Please try again.";
            Logger.LogError(ex, "ExecuteBusyAsync failed");
        }
        finally
        {
            IsBusy = false;
        }
    }
}
```

### HTTP resilience with `IHttpClientFactory` (+ policy)

Use retries only for transient and idempotent scenarios.

```csharp
builder.Services.AddHttpClient("api", client =>
{
    client.BaseAddress = new Uri("https://api.example.com/");
    client.Timeout = TimeSpan.FromSeconds(20);
});
```

If adding Polly:
- Retry transient network failures with bounded attempts/jitter.
- Add timeout and circuit breaker.
- Avoid blind retries for non-idempotent POST operations.

### Lifecycle cancellation and defensive navigation

Always tie async operations to cancellation sources that map to lifecycle/scope boundaries.

---

## 8. Trimming and AOT: The Silent Crash Factory

Release-only failures from trimming/AOT are common and often misdiagnosed as “random production crashes.”

### Ground truths
- Compatibility is a moving target across .NET/MAUI versions, platform, and third-party dependencies.
- Validate the exact `dotnet publish` artifacts you ship.
- Treat trimmer warnings as quality gates.

### CI quality gate examples

```bash
dotnet build -c Release /p:TrimMode=full /p:SuppressTrimAnalysisWarnings=false
dotnet build -c Release /p:TrimmerSingleWarn=false /p:WarningsAsErrors=IL2026,IL2046,IL2075
```

### Reflection-heavy code mitigation

When needed, use:
- `DynamicallyAccessedMembers`
- `DynamicDependency`
- Source-generated serializers instead of reflection-based serialization paths

### JSON source generation example

```csharp
[JsonSerializable(typeof(List<Order>))]
[JsonSourceGenerationOptions(WriteIndented = false)]
internal partial class AppJsonSerializerContext : JsonSerializerContext
{
}
```

Usage:

```csharp
var data = await response.Content.ReadFromJsonAsync(
    AppJsonSerializerContext.Default.ListOrder,
    cancellationToken: ct);
```

---

## 9. Testing Strategies That Catch Crashes Before Users Do

### Unit tests
- Validate ViewModel command behavior under success/failure/cancellation.
- Ensure fallback error states are set correctly.

```csharp
var asyncCommand = (IAsyncRelayCommand)vm.LoadOrdersCommand;
await asyncCommand.ExecuteAsync(null);
```

### UI/integration tests
- Rapid navigation churn (push/pop repeatedly).
- Background/foreground transitions during active network calls.
- Permission denial/revocation scenarios.
- Offline/slow-network profiles.
- Low-memory pressure scenarios.

### Soak tests
Run prolonged sessions (30–120 minutes) with repeated navigation + image-heavy flows to reveal leaks and retained pages.

### Release-mode test matrix
Test **Release** builds (trim/AOT enabled as shipped), not only Debug.

---

## 10. Building a Culture of Stability

Stability isn’t a one-off project; it’s an operating model.

- Make release health visible to the whole team.
- Assign clear ownership for top crash groups.
- Run lightweight postmortems on major incidents.
- Track MTTR and trend it over time.
- Reward prevention work, not just feature velocity.

---

## 11. Actionable Checklist

### Immediate (This Week)
- Add Sentry or Firebase Crashlytics
- Wire global exception handlers (`AppDomain`, `TaskScheduler`) + platform hooks as needed
- Initialize bindable state defaults
- Eliminate `async void` where possible
- Enable Source Link and symbol retention
- Define telemetry PII/redaction policy

### Short-Term (This Sprint)
- Introduce BaseViewModel safe execution wrapper
- Enforce lifecycle cancellation
- Add breadcrumbs for navigation/API/lifecycle
- Add debug diagnostics page behind `#if DEBUG` + internal gate
- Add JSON source generation where needed
- Add Release/trimmed build validation in CI
- Automate symbol upload/archive per release
- Introduce stabilization branch + hotfix cadence policy

### Ongoing
- Weekly crash-free review
- Fix top crashers by affected users first
- Test on low-end and older OS devices
- Use gradual rollouts
- Track startup p50/p95 regressions
- Validate shipped Release artifacts continuously
- Track and improve MTTR for severe crash regressions

---

Crashes happen. But with the right patterns, tools, and habits, they happen a lot less.

Start with visibility, build your safety net, and improve systematically. Your users—and your app store reviews—will thank you.