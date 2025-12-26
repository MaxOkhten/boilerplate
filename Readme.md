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

COVERAGE:

| Category | Examples | Importance |
|----------|----------|------------|
| **Data Privacy** | GDPR, CCPA, PIPL | CRITICAL - huge fines |
| **Accessibility** | WCAG 2.2, EAA | MANDATORY in EU from 2025 |
| **Financial** | PCI DSS, PSD2, AML | Required for payments |
| **Security** | ISO 27001, SOC2, Penetration | Always needed |
| **Internationalization** | i18n, l10n, RTL | Global user base |
| **Performance** | Load, Stress, Scalability | High traffic apps |
| **Cross-platform** | Mobile, Web, API | Multi-channel |

| Feature | Shows |
|---------|-------|
| Basic accessibility tests (Axe) | You know a11y matters |
| GDPR test examples | You understand data privacy |
| Security tests (auth, access control) | You think about security |
| i18n tests | You understand global apps |
| Performance checks | You care about UX |
| Cross-browser config | You test comprehensively |

RESOURCES:

### Compliance
- [GDPR Official Text](https://gdpr.eu/)
- [PCI DSS Quick Guide](https://www.pcisecuritystandards.org/)
- [European Accessibility Act Summary](https://ec.europa.eu/social/main.jsp?catId=1202)

### Practice
- [OWASP WebGoat](https://owasp.org/www-project-webgoat/) - Security testing practice
- [a11y Coffee](https://a11y.coffee/) - Accessibility learning