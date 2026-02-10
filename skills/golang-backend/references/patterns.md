# Go Backend Patterns Reference

## Dependency Injection Pattern

```go
// Define interfaces (ports) in the domain package
type UserRepository interface {
    Get(ctx context.Context, id string) (*User, error)
    Create(ctx context.Context, user *User) error
    List(ctx context.Context, filter UserFilter) ([]User, error)
}

// Service depends on interfaces, not implementations
type UserService struct {
    repo   UserRepository
    cache  Cache
    logger *slog.Logger
}

func NewUserService(repo UserRepository, cache Cache, logger *slog.Logger) *UserService {
    return &UserService{repo: repo, cache: cache, logger: logger}
}

// Wire everything in main.go
func main() {
    db := postgres.Connect(cfg.DatabaseURL)
    redis := redis.Connect(cfg.RedisURL)
    logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))

    userRepo := postgres.NewUserRepository(db)
    cache := redis.NewCache(redis)
    userSvc := service.NewUserService(userRepo, cache, logger)
    userHandler := http.NewUserHandler(userSvc, logger)
}
```

## Middleware Chain

```go
func Chain(h http.Handler, middlewares ...func(http.Handler) http.Handler) http.Handler {
    for i := len(middlewares) - 1; i >= 0; i-- {
        h = middlewares[i](h)
    }
    return h
}

// Logger middleware
func Logger(logger *slog.Logger) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            start := time.Now()
            wrapped := &responseWriter{ResponseWriter: w, status: 200}
            next.ServeHTTP(wrapped, r)
            logger.InfoContext(r.Context(), "request",
                "method", r.Method,
                "path", r.URL.Path,
                "status", wrapped.status,
                "duration", time.Since(start),
            )
        })
    }
}

// Auth middleware
func Auth(validator TokenValidator) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            token := r.Header.Get("Authorization")
            claims, err := validator.Validate(token)
            if err != nil {
                http.Error(w, "unauthorized", http.StatusUnauthorized)
                return
            }
            ctx := context.WithValue(r.Context(), claimsKey, claims)
            next.ServeHTTP(w, r.WithContext(ctx))
        })
    }
}

// Usage
mux := http.NewServeMux()
handler := Chain(mux, Logger(logger), Auth(validator), RateLimit(limiter))
```

## Graceful Shutdown

```go
func main() {
    ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
    defer stop()

    srv := &http.Server{Addr: ":8080", Handler: mux}

    go func() {
        if err := srv.ListenAndServe(); err != nil && err != http.ErrServerClosed {
            slog.Error("server error", "error", err)
        }
    }()

    <-ctx.Done()
    slog.Info("shutting down")

    shutdownCtx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    if err := srv.Shutdown(shutdownCtx); err != nil {
        slog.Error("shutdown error", "error", err)
    }
}
```

## Repository Pattern with sqlc

```sql
-- queries/users.sql
-- name: GetUser :one
SELECT id, email, name, created_at FROM users WHERE id = $1;

-- name: ListUsers :many
SELECT id, email, name, created_at FROM users
WHERE ($1::text IS NULL OR email ILIKE '%' || $1 || '%')
ORDER BY created_at DESC
LIMIT $2 OFFSET $3;

-- name: CreateUser :one
INSERT INTO users (email, name) VALUES ($1, $2)
RETURNING id, email, name, created_at;
```

## Errgroup for Parallel Operations

```go
func (s *DashboardService) GetDashboard(ctx context.Context, userID string) (*Dashboard, error) {
    var (
        stats    *Stats
        activity []Activity
        alerts   []Alert
    )

    g, ctx := errgroup.WithContext(ctx)

    g.Go(func() error {
        var err error
        stats, err = s.statsRepo.Get(ctx, userID)
        return err
    })

    g.Go(func() error {
        var err error
        activity, err = s.activityRepo.Recent(ctx, userID, 10)
        return err
    })

    g.Go(func() error {
        var err error
        alerts, err = s.alertRepo.Active(ctx, userID)
        return err
    })

    if err := g.Wait(); err != nil {
        return nil, fmt.Errorf("fetching dashboard: %w", err)
    }

    return &Dashboard{Stats: stats, Activity: activity, Alerts: alerts}, nil
}
```

## Health Check Endpoint

```go
type HealthChecker struct {
    db    *pgxpool.Pool
    redis *redis.Client
}

func (h *HealthChecker) Check(w http.ResponseWriter, r *http.Request) {
    ctx, cancel := context.WithTimeout(r.Context(), 5*time.Second)
    defer cancel()

    checks := map[string]string{}
    healthy := true

    if err := h.db.Ping(ctx); err != nil {
        checks["database"] = "unhealthy: " + err.Error()
        healthy = false
    } else {
        checks["database"] = "healthy"
    }

    if err := h.redis.Ping(ctx).Err(); err != nil {
        checks["cache"] = "unhealthy: " + err.Error()
        healthy = false
    } else {
        checks["cache"] = "healthy"
    }

    status := http.StatusOK
    if !healthy {
        status = http.StatusServiceUnavailable
    }

    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    json.NewEncoder(w).Encode(map[string]any{
        "status": map[bool]string{true: "healthy", false: "unhealthy"}[healthy],
        "checks": checks,
    })
}
```
