

TODO:
Make Mock appp for automation testing

PLAN:

| Aspect | Acceptance |
|--------|--------------|
| Tests | 20+ organized tests |
| Structure | POM + clear architecture |
| CI/CD | Full pipeline + reports |
| Documentation | Detailed README |
| Error handling | Retry logic, custom errors |
| Parallelization | Yes |
| Multi-browser | Yes |


STACK:

| Layer | Tool |
|-------|------|
| **UI Testing** | Playwright |
| **API Testing** | Playwright API / Supertest |
| **Language** | TypeScript |
| **CI/CD** | GitHub Actions |
| **Reporting** | Allure |
| **Containerization** | Docker |

FEATURES:

- [ ] **Page Object Model (POM)** - Clean, reusable code structure
- [ ] **CI/CD Pipeline** - Tests run automatically on GitHub
- [ ] **Cross-browser testing** - Chrome, Firefox, Safari
- [ ] **Parallel execution** - Tests run simultaneously
- [ ] **Good documentation** - README explaining how to run everything
- [ ] **API + UI tests** - Use 2 mock apps for that
- [ ] **Test data management** - Fixtures, factories, or environment variables

- [ ] Visual regression testing (screenshot comparison)
- [ ] Accessibility testing (a11y - very important in EU!)
- [ ] Docker support - Run anywhere
- [ ] Allure reports with history
- [ ] Database testing - SQL assertions
- [ ] Mock server - For isolated API testing

DEMO APPS:

| App | URL | Best For |
|-----|-----|----------|
| Swag Labs | saucedemo.com | E-commerce UI flows |
| Restful Booker | restful-booker.herokuapp.com | API testing |
| The Internet | the-internet.herokuapp.com | Various UI patterns |
| JSONPlaceholder | jsonplaceholder.typicode.com | Simple API tests |
| Akveo | Mock App for UI: https://github.com/akveo/ngx-admin | UI |