create a dotnet monorepo around a cirtuit breaker library implementation.
the implementation should implement a DRY KISS circuit breaker with the proper abstractions that can act in process and cross process (assuming the DI register communication layer like redis). the circuit breaker API should be tuned to for stream / queue consumer, i.e. when the circuit is open it should await on it before consuming the next message. 

## Constitution

- The code should be clean, proffecional and efficient.
- The code should be fully documented.
- Use Polly only where it fit the initial requirement and keep the code clean and simple.
  - If Polly doesn't fit just peek whatever useful
- Avoid using Polly where it doesn't fit the requirement and the simplicity.
- the code must be thread but son't use lock.

## Telemetry

Support OTEL traces & event & metrics to report the circuit lifetime

### Metrics

Counter for state changes of the circuit state.

### Traces

for the duration of waiting when the circuit is open

### Event

for state changes of the circuit state.

## Implementation suggestion

Use ManualResetEventSlim for hanging on the circuit

## Configuration Objects

Use the following class for the circuit breaker, by adding a NuGet reference to  [Polly](https://github.com/App-vNext/Polly) 

```xml
<PackageReference Include="Polly" Version="8.6.5" />
```

give the nessasary credit to [Polly](https://github.com/App-vNext/Polly) for the following code block.

```cs
/// <summary>
/// The options associated with the individual resilience strategy.
/// </summary>
public abstract class ResilienceStrategyOptions
{
    /// <summary>
    /// Gets or sets the name of the strategy.
    /// </summary>
    /// <remarks>
    /// This name uniquely identifies a particular instance of a specific strategy and is also included
    /// in the telemetry that is produced by the individual resilience strategies.
    /// </remarks>
    /// <value>The default value is <see langword="null"/>.</value>
    public string? Name { get; set; }
}

/// <summary>
/// The options for circuit breaker resilience strategy.
/// </summary>
/// <typeparam name="TResult">The type of result the circuit breaker strategy handles.</typeparam>
/// <remarks>
/// The circuit will break if, within any time-slice of duration <see cref="SamplingDuration"/>,
/// the proportion of actions resulting in a handled exception exceeds <see cref="FailureRatio"/>,
/// provided also that the number of actions through the circuit in the time-slice is at least <see cref="MinimumThroughput"/>.
/// <para>
/// The circuit will stay broken for the <see cref="CircuitBreakerStrategyOptions{TResult}.BreakDuration"/>.
/// Any attempt to execute this while the circuit is broken, will immediately throw a <see cref="BrokenCircuitException"/> containing the exception
/// that broke the circuit.
/// </para>
/// <para>
/// If the first action after the break duration period results in a handled exception, the circuit will break
/// again for another <see cref="CircuitBreakerStrategyOptions{TResult}.BreakDuration"/>; if no exception is thrown, the circuit will reset.
/// </para>
/// </remarks>
public class CircuitBreakerStrategyOptions<TResult> : ResilienceStrategyOptions
{
    /// <summary>
    /// Initializes a new instance of the <see cref="CircuitBreakerStrategyOptions{TResult}"/> class.
    /// </summary>
    public CircuitBreakerStrategyOptions() => Name = CircuitBreakerConstants.DefaultName;

    /// <summary>
    /// Gets or sets the failure-to-success ratio at which the circuit will break.
    /// </summary>
    /// <remarks>
    /// A number between zero and one (inclusive) e.g. 0.5 represents breaking if 50% or more of actions result in a handled failure.
    /// </remarks>
    /// <value>A ratio number higher than 0, up to 1. The default value is 0.1 (i.e. 10%).</value>
    [Range(0, 1.0)]
    public double FailureRatio { get; set; } = CircuitBreakerConstants.DefaultFailureRatio;

    /// <summary>
    /// Gets or sets the minimum throughput: this many actions or more must pass through the circuit in the time-slice,
    /// for statistics to be considered significant and the circuit-breaker to come into action.
    /// </summary>
    /// <value>
    /// The default value is 100. The value must be 2 or greater.
    /// </value>
    [Range(CircuitBreakerConstants.MinimumValidThroughput, int.MaxValue)]
    public int MinimumThroughput { get; set; } = CircuitBreakerConstants.DefaultMinimumThroughput;

    /// <summary>
    /// Gets or sets the duration of the sampling over which failure ratios are assessed.
    /// </summary>
    /// <value>
    /// The default value is 30 seconds. Value must be greater than 0.5 seconds.
    /// </value>
    [Range(typeof(TimeSpan), "00:00:00.500", "1.00:00:00")]
    [UnconditionalSuppressMessage("Trimming", "IL2026", Justification = "Addressed with DynamicDependency on ValidationHelper.Validate method")]
    public TimeSpan SamplingDuration { get; set; } = CircuitBreakerConstants.DefaultSamplingDuration;

    /// <summary>
    /// Gets or sets the duration of break the circuit will stay open before resetting.
    /// </summary>
    /// <value>
    /// The default value is 5 seconds. Value must be greater than 0.5 seconds.
    /// </value>
    [Range(typeof(TimeSpan), "00:00:00.500", "1.00:00:00")]
    [UnconditionalSuppressMessage("Trimming", "IL2026", Justification = "Addressed with DynamicDependency on ValidationHelper.Validate method")]
    public TimeSpan BreakDuration { get; set; } = CircuitBreakerConstants.DefaultBreakDuration;

    /// <summary>
    /// Gets or sets an optional delegate to use to dynamically generate the break duration.
    /// </summary>
    /// <value>
    /// The default value is <see langword="null"/>.
    /// </value>
    public Func<BreakDurationGeneratorArguments, ValueTask<TimeSpan>>? BreakDurationGenerator { get; set; }

    /// <summary>
    /// Gets or sets a predicate that determines whether the outcome should be handled by the circuit breaker.
    /// </summary>
    /// <value>
    /// The default value is a predicate that handles circuit breaker on any exception except <see cref="OperationCanceledException"/>.
    /// This property is required.
    /// </value>
    [Required]
    public Func<CircuitBreakerPredicateArguments<TResult>, ValueTask<bool>> ShouldHandle { get; set; } = DefaultPredicates<CircuitBreakerPredicateArguments<TResult>, TResult>.HandleOutcome;

    /// <summary>
    /// Gets or sets the event that is raised when the circuit resets to a <see cref="CircuitState.Closed"/> state.
    /// </summary>
    /// <remarks>
    /// The callbacks registered to this event are invoked with eventual consistency. There is no guarantee that the circuit breaker
    /// doesn't change the state before the callbacks finish. If you need to know the up-to-date state of the circuit breaker use
    /// the <see cref="CircuitBreakerStateProvider.CircuitState"/> property.
    /// <para>
    /// Note that these events might be executed asynchronously at a later time when the circuit state is no longer the same as at the point of invocation of the event.
    /// However, the invocation order of the <see cref="OnOpened"/>, <see cref="OnClosed"/>, and <see cref="OnHalfOpened"/> events is always
    /// maintained to ensure the correct sequence of state transitions.
    /// </para>
    /// </remarks>
    /// <value>The default value is <see langword="null"/>.</value>
    public Func<OnCircuitClosedArguments<TResult>, ValueTask>? OnClosed { get; set; }

    /// <summary>
    /// Gets or sets the event that is raised when the circuit transitions to an <see cref="CircuitState.Open"/> state.
    /// </summary>
    /// <remarks>
    /// The callbacks registered to this event are invoked with eventual consistency. There is no guarantee that the circuit breaker
    /// doesn't change the state before the callbacks finish. If you need to know the up-to-date state of the circuit breaker use
    /// the <see cref="CircuitBreakerStateProvider.CircuitState"/> property.
    /// <para>
    /// Note that these events might be executed asynchronously at a later time when the circuit state is no longer the same as at the point of invocation of the event.
    /// However, the invocation order of the <see cref="OnOpened"/>, <see cref="OnClosed"/>, and <see cref="OnHalfOpened"/> events is always
    /// maintained to ensure the correct sequence of state transitions.
    /// </para>
    /// </remarks>
    /// <value>The default value is <see langword="null"/>.</value>
    public Func<OnCircuitOpenedArguments<TResult>, ValueTask>? OnOpened { get; set; }

    /// <summary>
    /// Gets or sets the event that is raised when when the circuit transitions to an <see cref="CircuitState.HalfOpen"/> state.
    /// </summary>
    /// <remarks>
    /// The callbacks registered to this event are invoked with eventual consistency. There is no guarantee that the circuit breaker
    /// doesn't change the state before the callbacks finish. If you need to know the up-to-date state of the circuit breaker use
    /// the <see cref="CircuitBreakerStateProvider.CircuitState"/> property.
    /// <para>
    /// Note that these events might be executed asynchronously at a later time when the circuit state is no longer the same as at the point of invocation of the event.
    /// However, the invocation order of the <see cref="OnOpened"/>, <see cref="OnClosed"/>, and <see cref="OnHalfOpened"/> events is always
    /// maintained to ensure the correct sequence of state transitions.
    /// </para>
    /// </remarks>
    /// <value>The default value is <see langword="null"/>.</value>
    public Func<OnCircuitHalfOpenedArguments, ValueTask>? OnHalfOpened { get; set; }

    /// <summary>
    /// Gets or sets the manual control for the circuit breaker.
    /// </summary>
    /// <value>The default value is <see langword="null"/>.</value>
    public CircuitBreakerManualControl? ManualControl { get; set; }

    /// <summary>
    /// Gets or sets the state provider for the circuit breaker.
    /// </summary>
    /// <value>The default value is <see langword="null"/>.</value>
    public CircuitBreakerStateProvider? StateProvider { get; set; }
}


/// <summary>
/// Represents arguments used to generate a dynamic break duration for a circuit breaker.
/// </summary>
public readonly struct BreakDurationGeneratorArguments
{
    /// <summary>
    /// Initializes a new instance of the <see cref="BreakDurationGeneratorArguments"/> struct.
    /// </summary>
    /// <param name="failureRate">The failure rate at which the circuit breaker should trip.
    /// It represents the ratio of failed actions to the total executed actions.</param>
    /// <param name="failureCount">The number of failures that have occurred.
    /// This count is used to determine if the failure threshold has been reached.</param>
    /// <param name="context">The resilience context providing additional information
    /// about the execution state and failures.</param>
    [EditorBrowsable(EditorBrowsableState.Never)]
    public BreakDurationGeneratorArguments(
        double failureRate,
        int failureCount,
        ResilienceContext context)
    {
        FailureRate = failureRate;
        FailureCount = failureCount;
        Context = context;
        HalfOpenAttempts = 0;
    }

    /// <summary>
    /// Initializes a new instance of the <see cref="BreakDurationGeneratorArguments"/> struct.
    /// </summary>
    /// <param name="failureRate">The failure rate at which the circuit breaker should trip.
    /// It represents the ratio of failed actions to the total executed actions.</param>
    /// <param name="failureCount">The number of failures that have occurred.
    /// This count is used to determine if the failure threshold has been reached.</param>
    /// <param name="context">The resilience context providing additional information
    /// about the execution state and failures.</param>
    /// <param name="halfOpenAttempts">The number of half-open attempts.</param>
    public BreakDurationGeneratorArguments(
        double failureRate,
        int failureCount,
        ResilienceContext context,
        int halfOpenAttempts)
    {
        FailureRate = failureRate;
        FailureCount = failureCount;
        Context = context;
        HalfOpenAttempts = halfOpenAttempts;
    }

    /// <summary>
    /// Gets the failure rate that represents the ratio of failures to total actions.
    /// </summary>
    public double FailureRate { get; }

    /// <summary>
    /// Gets the count of failures that have occurred.
    /// </summary>
    public int FailureCount { get; }

    /// <summary>
    /// Gets the context that provides additional information about the resilience operation.
    /// </summary>
    public ResilienceContext Context { get; }

    /// <summary>
    /// Gets the number of half-open attempts.
    /// </summary>
    public int HalfOpenAttempts { get; }
}

/// <summary>
/// Arguments used by <see cref="CircuitBreakerStrategyOptions{TResult}.ShouldHandle"/> predicate.
/// </summary>
/// <typeparam name="TResult">The type of result.</typeparam>
/// <remarks>
/// Always use the constructor when creating this struct, otherwise we do not guarantee binary compatibility.
/// </remarks>
public readonly struct CircuitBreakerPredicateArguments<TResult> : IOutcomeArguments<TResult>
{
    /// <summary>
    /// Initializes a new instance of the <see cref="CircuitBreakerPredicateArguments{TResult}"/> struct.
    /// </summary>
    /// <param name="outcome">The context in which the resilience operation or event occurred.</param>
    /// <param name="context">The outcome of the resilience operation or event.</param>
    public CircuitBreakerPredicateArguments(ResilienceContext context, Outcome<TResult> outcome)
    {
        Context = context;
        Outcome = outcome;
    }

    /// <summary>
    /// Gets the outcome of the user-specified callback.
    /// </summary>
    public Outcome<TResult> Outcome { get; }

    /// <summary>
    /// Gets the context of this event.
    /// </summary>
    public ResilienceContext Context { get; }
}

/// <summary>
/// Arguments used by <see cref="CircuitBreakerStrategyOptions{TResult}.OnClosed"/> event.
/// </summary>
/// <typeparam name="TResult">The type of result.</typeparam>
/// <remarks>
/// Always use the constructor when creating this struct, otherwise we do not guarantee binary compatibility.
/// </remarks>
public readonly struct OnCircuitClosedArguments<TResult> : IOutcomeArguments<TResult>
{
    /// <summary>
    /// Initializes a new instance of the <see cref="OnCircuitClosedArguments{TResult}"/> struct.
    /// </summary>
    /// <param name="outcome">The context in which the resilience operation or event occurred.</param>
    /// <param name="context">The outcome of the resilience operation or event.</param>
    /// <param name="isManual">Indicates whether the circuit was closed manually by using <see cref="CircuitBreakerManualControl"/>.</param>
    public OnCircuitClosedArguments(ResilienceContext context, Outcome<TResult> outcome, bool isManual)
    {
        Context = context;
        Outcome = outcome;
        IsManual = isManual;
    }

    /// <summary>
    /// Gets the outcome that caused the circuit breaker to be closed.
    /// </summary>
    public Outcome<TResult> Outcome { get; }

    /// <summary>
    /// Gets the context of this event.
    /// </summary>
    public ResilienceContext Context { get; }

    /// <summary>
    /// Gets a value indicating whether the circuit was closed manually by using <see cref="CircuitBreakerManualControl"/>.
    /// </summary>
    public bool IsManual { get; }
}

/// <summary>
/// Arguments used by <see cref="CircuitBreakerStrategyOptions{TResult}.OnOpened"/> event.
/// </summary>
/// <typeparam name="TResult">The type of result.</typeparam>
/// <remarks>
/// Always use the constructor when creating this struct, otherwise we do not guarantee binary compatibility.
/// </remarks>
public readonly struct OnCircuitOpenedArguments<TResult> : IOutcomeArguments<TResult>
{
    /// <summary>
    /// Initializes a new instance of the <see cref="OnCircuitOpenedArguments{TResult}"/> struct.
    /// </summary>
    /// <param name="outcome">The context in which the resilience operation or event occurred.</param>
    /// <param name="context">The outcome of the resilience operation or event.</param>
    /// <param name="breakDuration">The duration of break.</param>
    /// <param name="isManual">Indicates whether the circuit was opened manually by using <see cref="CircuitBreakerManualControl"/>.</param>
    public OnCircuitOpenedArguments(ResilienceContext context, Outcome<TResult> outcome, TimeSpan breakDuration, bool isManual)
    {
        Context = context;
        Outcome = outcome;
        BreakDuration = breakDuration;
        IsManual = isManual;
    }

    /// <summary>
    /// Gets the outcome that caused the circuit to open.
    /// </summary>
    public Outcome<TResult> Outcome { get; }

    /// <summary>
    /// Gets the context of this event.
    /// </summary>
    public ResilienceContext Context { get; }

    /// <summary>
    /// Gets the duration of break.
    /// </summary>
    public TimeSpan BreakDuration { get; }

    /// <summary>
    /// Gets a value indicating whether the circuit was opened manually by using <see cref="CircuitBreakerManualControl"/>.
    /// </summary>
    public bool IsManual { get; }
}

/// <summary>
/// Arguments used by <see cref="CircuitBreakerStrategyOptions{TResult}.OnHalfOpened"/> event.
/// </summary>
/// <remarks>
/// Always use the constructor when creating this struct, otherwise we do not guarantee binary compatibility.
/// </remarks>
public readonly struct OnCircuitHalfOpenedArguments
{
    /// <summary>
    /// Initializes a new instance of the <see cref="OnCircuitHalfOpenedArguments"/> struct.
    /// </summary>
    /// <param name="context">The context instance.</param>
    public OnCircuitHalfOpenedArguments(ResilienceContext context) => Context = context;

    /// <summary>
    /// Gets the context associated with the execution of a user-provided callback.
    /// </summary>
    public ResilienceContext Context { get; }
}

/// <summary>
/// Allows manual control of the circuit-breaker.
/// </summary>
/// <remarks>
/// The instance of this class can be reused across multiple circuit breakers.
/// </remarks>
public sealed class CircuitBreakerManualControl
{
    private readonly object _lock = new();
    private readonly HashSet<Func<ResilienceContext, Task>> _onIsolate = [];
    private readonly HashSet<Func<ResilienceContext, Task>> _onReset = [];
    private bool _isolated;

    /// <summary>
    /// Initializes a new instance of the <see cref="CircuitBreakerManualControl"/> class.
    /// </summary>
    public CircuitBreakerManualControl()
    {
    }

    /// <summary>
    /// Initializes a new instance of the <see cref="CircuitBreakerManualControl"/> class.
    /// </summary>
    /// <param name="isIsolated">Determines whether the circuit breaker is isolated immediately after construction.</param>
    public CircuitBreakerManualControl(bool isIsolated) => _isolated = isIsolated;

    internal bool IsEmpty => _onIsolate.Count == 0;

    internal IDisposable Initialize(Func<ResilienceContext, Task> onIsolate, Func<ResilienceContext, Task> onReset)
    {
        bool isolated;
        lock (_lock)
        {
            _onIsolate.Add(onIsolate);
            _onReset.Add(onReset);
            isolated = _isolated;
        }

        // if the control indicates that circuit breaker should be isolated, we isolate it right away
        if (isolated)
        {
            var context = ResilienceContextPool.Shared.Get().Initialize<VoidResult>(isSynchronous: true);
            onIsolate(context).GetAwaiter().GetResult();
        }

        return new RegistrationDisposable(this, onIsolate, onReset);
    }

    private void Remove(Func<ResilienceContext, Task> onIsolate, Func<ResilienceContext, Task> onReset)
    {
        lock (_lock)
        {
            _onIsolate.Remove(onIsolate);
            _onReset.Remove(onReset);
        }
    }

    /// <summary>
    /// Isolates (opens) the circuit manually, and holds it in this state until a call to <see cref="CloseAsync(CancellationToken)"/> is made.
    /// </summary>
    /// <param name="cancellationToken">The cancellation token.</param>
    /// <returns>The instance of <see cref="Task"/> that represents the asynchronous execution.</returns>
    /// <exception cref="ObjectDisposedException">Thrown when calling this method after this object is disposed.</exception>
    public async Task IsolateAsync(CancellationToken cancellationToken = default)
    {
        Func<ResilienceContext, Task>[] callbacks;
        lock (_lock)
        {
            callbacks = [.. _onIsolate];
            _isolated = true;
        }

        var context = ResilienceContextPool.Shared.Get(cancellationToken).Initialize<VoidResult>(isSynchronous: false);

        try
        {
            foreach (var action in callbacks)
            {
                await action(context).ConfigureAwait(context.ContinueOnCapturedContext);
            }
        }
        finally
        {
            ResilienceContextPool.Shared.Return(context);
        }
    }

    /// <summary>
    /// Closes the circuit, and resets any statistics controlling automated circuit-breaking.
    /// </summary>
    /// <param name="cancellationToken">The cancellation token.</param>
    /// <returns>The instance of <see cref="Task"/> that represents the asynchronous execution.</returns>
    /// <exception cref="ObjectDisposedException">Thrown when calling this method after this object is disposed.</exception>
    public async Task CloseAsync(CancellationToken cancellationToken = default)
    {
        Func<ResilienceContext, Task>[] callbacks;
        lock (_lock)
        {
            callbacks = [.. _onReset];
            _isolated = false;
        }

        var context = ResilienceContextPool.Shared.Get(cancellationToken).Initialize<VoidResult>(isSynchronous: false);

        try
        {
            foreach (var action in callbacks)
            {
                await action(context).ConfigureAwait(context.ContinueOnCapturedContext);
            }
        }
        finally
        {
            ResilienceContextPool.Shared.Return(context);
        }
    }

    private sealed class RegistrationDisposable(CircuitBreakerManualControl owner, Func<ResilienceContext, Task> onIsolate, Func<ResilienceContext, Task> onReset) : IDisposable
    {
        private readonly CircuitBreakerManualControl _owner = owner;
        private readonly Func<ResilienceContext, Task> _onIsolate = onIsolate;
        private readonly Func<ResilienceContext, Task> _onReset = onReset;

        public void Dispose() => _owner.Remove(_onIsolate, _onReset);
    }
}

/// <summary>
/// Allows retrieval of the circuit breaker state.
/// </summary>
public sealed class CircuitBreakerStateProvider
{
    private Func<CircuitState>? _circuitStateProvider;

    internal void Initialize(Func<CircuitState> circuitStateProvider)
    {
        if (_circuitStateProvider != null)
        {
            throw new InvalidOperationException($"This instance of '{nameof(CircuitBreakerStateProvider)}' is already initialized and cannot be used in a different circuit-breaker strategy.");
        }

        _circuitStateProvider = circuitStateProvider;
    }

    /// <summary>
    /// Gets a value indicating whether the state provider is initialized.
    /// </summary>
    /// <remarks>
    /// The initialization happens when the circuit-breaker strategy is attached to this class.
    /// This happens when the final strategy is created by the <see cref="ResiliencePipelineBuilder.Build"/> call.
    /// </remarks>
    internal bool IsInitialized => _circuitStateProvider != null;

    /// <summary>
    /// Gets the state of the underlying circuit.
    /// </summary>
    public CircuitState CircuitState => _circuitStateProvider?.Invoke() ?? CircuitState.Closed;
}


```