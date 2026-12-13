---
name: filament-conventions
description: The owner's standing rules and decisions for every Filament panel and public website of the team. Activate before building or reviewing any Filament screen, dashboard, table, form, public page or template, and whenever the owner gives an instruction that could hold in more than one project.
---

# Filament Conventions

The rules live in this package's guidelines, merged by Laravel Boost into the agent files of every project:

- `filament-panels.md`: panels, tables, trash, tabs, forms, dashboards and verified Filament facts.
- `public-websites.md`: tenant and platform websites, templates, maps and menus.
- `working-rules.md`: how the team works, and the checklist to judge a screen.

## Before you build

1. Search the starter kit, then Cademia (the reference project), then these guidelines. Never ask the owner what one of them answers.
2. Read the guideline sections that cover the screen, and follow them.
3. Build it in the starter kit when it fits every project; the product only pulls it.

## Before you call a screen done

Look at its screenshots (desktop and phone, Arabic and English, light and dark) and go through "Judge each screen as its user would" in Working Rules. When the owner gave a reference design, compare the measured colors, backgrounds and sizes of the same page, not only the layout.

## When the owner gives a new instruction

An instruction the owner gives (or repeats) that could hold in another project is a decision of this package:

1. Write it into the guideline file it belongs to, in the same change as the code, in plain English, as a rule and not a story.
2. Commit it in the package repository (`github.com/Mo7mud/filament-conventions`), and, with the owner's approval, push it and tag the next version.
3. In the starter kit: `composer update mo7mud/filament-conventions` and `php artisan boost:update`, then pull the kit into each product.

A choice that was never the owner's (a limit, a gate, a default copied from another project) is not a decision: trace where it came from before keeping it, and ask the owner when it changes what a customer can do.
