# FinTrack — Personal Finance Dashboard

A Ruby on Rails foundation for a personal finance dashboard.

## Current status

Early-stage project. The current routes expose Rails health and PWA-related endpoints. Transaction management, financial dashboards and authentication are planned features rather than verified functionality.

## Technology stack

- Ruby 3.4.4 and Rails 8.1.2
- SQLite and Active Record
- Hotwire (Turbo and Stimulus), Importmap and Propshaft
- Puma
- Solid Queue, Solid Cache and Solid Cable dependencies

## Local setup

Install Ruby 3.4.4, Bundler and SQLite, then run:

```bash
bundle install
bin/rails db:prepare
bin/rails server
```

Check the application health at `http://localhost:3000/up`.

## Verification

```bash
bin/rails test
bin/rubocop
bin/brakeman --no-pager
bin/bundler-audit
```

Test results have not been independently verified.

## Roadmap

- User authentication and account isolation
- Income and expense transactions with categories
- Decimal-safe financial calculations and validation
- Monthly summaries and dashboard charts
- Model, request and system tests

## Author

[Ritika Mishra](https://github.com/ritikamishra03)
