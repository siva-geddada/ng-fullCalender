# Working on the library

```
.
├── projects/ngx-calendar-kit/        # the library
│   ├── src/lib/core/                 # Angular-free logic: dates, normalization, layout, recurrence
│   ├── src/lib/state/                # store, context, text, view registry
│   ├── src/lib/components/           # root, toolbar, body, popover, templates
│   ├── src/lib/views/                # time grid, month, year, agenda, timeline
│   ├── src/styles/                   # SCSS tokens, themes and per-view styles
│   └── views/*, context/, module/    # secondary entry points
├── src/                              # demo app
└── docs/images/                      # screenshots used in the docs
```

| Task | Command |
| --- | --- |
| Install | `npm ci` |
| Build the library | `npx ng build ngx-calendar-kit` (add `--watch` while developing) |
| Run the demo | `npx ng serve sample` |
| Tests | `npx ng test ngx-calendar-kit --watch=false` and `npx ng test sample --watch=false` |

A one-off `ng build` wipes `dist/` and breaks a running `ng serve`. Use `--watch`, or restart the dev server after a build.

**Publishing:** raise `version` in `projects/ngx-calendar-kit/package.json`, run `npx ng build ngx-calendar-kit`, then `npm login` and `npm publish ./dist/ngx-calendar-kit --access public`. npm asks for two-factor confirmation. A version number can only be used once.

**Source and issues:** [GitHub repository](https://github.com/siva-geddada/ng-fullCalender) · [Report an issue](https://github.com/siva-geddada/ng-fullCalender/issues)
