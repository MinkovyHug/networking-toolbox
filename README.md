

## Code Style

networking-toolbox follows standard code style conventions:

- **Java**: Google Java Format (enforced by `spotless`)
- **Kotlin**: ktlint with `.editorconfig`
- **SQL**: Uppercase keywords, 2-space indent, trailing commas

### Check & Fix
```bash
# Check style
./mvnw spotless:check

# Auto-fix
./mvnw spotless:apply

# Static analysis
./mvnw checkstyle:check pmd:check spotbugs:check
```
