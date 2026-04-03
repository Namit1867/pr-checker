# PR Review Checklist

## Security
- [ ] No hardcoded secrets, API keys, or credentials
- [ ] Input validation on all user-facing endpoints
- [ ] SQL queries use parameterized statements
- [ ] No unsafe deserialization
- [ ] Auth checks on new endpoints
- [ ] CORS configuration is restrictive

## Correctness
- [ ] Edge cases handled (null, empty, boundary values)
- [ ] Error handling is appropriate (not swallowing errors)
- [ ] Database migrations are reversible
- [ ] No race conditions in concurrent code

## Performance
- [ ] No N+1 query patterns
- [ ] Large datasets are paginated
- [ ] Expensive operations are cached or batched
- [ ] No unbounded loops or recursion

## Testing
- [ ] New code has corresponding tests
- [ ] Edge cases are tested
- [ ] Tests are deterministic (no flaky timing dependencies)

## Maintainability
- [ ] Public APIs have documentation
- [ ] No dead code introduced
- [ ] Changes are backward compatible (or migration path documented)
