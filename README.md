# Re-former (Forms)

This is part of the Forms Project in [The Odin Project's Ruby on Rails Curriculum](https://www.theodinproject.com/).

透過手刻 HTML form 與使用 `form_with` helper 的對比，理解 Rails 表單的底層機制：CSRF 防護、params 巢狀結構、Strong Parameters。

## Stack

- Ruby 3.4.6 / Rails 8.1
- SQLite + Solid Cache / Solid Queue / Solid Cable
- Hotwire (Turbo + Stimulus) + importmap-rails + Propshaft

## Run

```bash
bin/setup           # install deps, prepare DB, start server
bin/rails server    # start dev server only
bin/rails test      # run tests
```

Then visit <http://localhost:3000/users/new>.
