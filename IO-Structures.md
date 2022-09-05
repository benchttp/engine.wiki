## `RunConfiguration`

<blockquote>client → engine</blockquote>

### Go

```go
// RunConfiguration is the configuration for a Benchttp Run
type RunConfiguration struct {
	Request struct {
		Method string
		URL    *url.URL
		Header http.Header
		Body   Body
	}

	Runner struct {
		Requests       int
		Concurrency    int
		Interval       time.Duration
		RequestTimeout time.Duration
		GlobalTimeout  time.Duration
	}

	Tests []struct {
		Name      string
		Field     Field
		Predicate Predicate
		Target    int | time.Duration
	}
}
```

### YAML

```yaml
request:
  method: GET # string
  url: https://a.b.com # string
  queryParams: # Map<string, string>
    fib: 30
  header: # Map<string, string[]>
    key0: [val0, val1]
    key1: [val0]
  body:
    type: raw # only "raw" accepted
    content: '{"key0":"val0","key1":"val1"}' # string

runner:
  requests: 100      # number (integer)
  concurrency: 1     # number (integer)
  interval: 50ms     # string (Go parsable time.Duration)
  requestTimeout: 2s # string (Go parsable time.Duration)
  globalTimeout: 60s # string (Go parsable time.Duration)

tests:
  - name: minimum response time # string
    field: MIN                  # MEAN | MIN | MAX | FAILURE_COUNT | SUCCESS_COUNT | TOTAL_COUNT
    predicate: GT               # EQ | NEQ | GT | GTE | LT | LTE
    target: 80ms                # number (int) | string (Go parsable time.Duration)
  - name: maximum response time
    field: MAX
    predicate: LTE
    target: 120ms
  - name: 100% availability
    field: FAILURE_COUNT
    predicate: EQ
    target: 0

```

## `RunResult`

<blockquote>engine → client</blockquote>

### Go

```go
// RunResult is the overall result of a Benchttp run.
type RunResult struct {
	// MetricsAggregate is an aggregate of metrics
	// from recorded request results.
	MetricsAggregate struct {
                // TimeStats type
		ResponseTimes                  struct{
			Min, Max, Mean, Median, StdDev time.Duration
			Deciles                        map[int]time.Duration
		}
		StatusCodesDistribution        map[string]int
		RequestEventTimes              map[requester.Event]TimeStats
		Records                        []struct{
			ResponseTime time.Duration
		}
		RequestFailures                []struct{
			Reason string
		}
	}

	// Test is the result of the tests ran on the metrics.
	Test struct {
		GlobalPass bool
		Results    []struct {
			Name   string
			Pass   bool
			Reason string
		}
	}

	// Metadata gathers meta information about the Run.
	Metadata struct {
		Config     config.Global
		FinishedAt time.Time
		StartedAt  time.Time
		RunEvents  []struct {
			Name string // or "Type"
			Time time.Time
		}
		// Hardware struct{} // TODO
	}
}

```

## `RunProgress`

<blockquote>engine → client</blockquote>

### Go

```go
// RunProgress represents the progression of a benchmark at a given time.
type RunProgress struct {
    // Done reflects whether the run is over
    Done bool

    // Error reflects any internal error occurring during the run
    Error error

    // DoneCount is the current count of requests done
    DoneCount int

    // MaxCount is the maximum number of requests to do
    // (equal to Config.Runner.Requests)
    MaxCount int

    // Timeout is the global timeout for the run
    // (equal to Config.Runner.GlobalTimeout)
    Timeout time.Duration

    // Elapsed is the time elapsed since the run started
    Elapsed time.Duration
}
```