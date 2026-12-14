---
name: domain
description: "Find and buy a domain (.com, .net, .xyz) for one of the user's nodcut.com sites, so it answers at www.example.com. NodCut registers it in the user's name for a year (.com 205 000 so'm, .net 200 000, .xyz 190 000 on Payme; $16, $16, $15 by card abroad; money only, never credits) and connects it to the site itself. Use when the user wants their own domain, a .com, a web address without nodcut.com, or asks whether a domain is free. Usage: /nodcut:domain [name or domain] [site]."
argument-hint: "[name or domain] [site]"
---

# A domain for a nodcut.com site

The user may not be technical: speak their language, keep each message short, and don't show commands, JSON or HTTP codes unless something fails and the detail helps.

Arguments: `$ARGUMENTS`. They may hold a name or domain to search, the site it is for, both or neither.

A domain belongs to one of the user's live sites. If they have no site yet, publish one first (`/nodcut:deploy`). A domain they already own (bought elsewhere) is connected in the NodCut app instead: app.nodcut.com → the site → Domen.

## 1. Search
- **Connector (preferred):** call `search_domains` with `query` (a name or a few words, e.g. `sweet bakery`, or a full domain).
- **Claude Code without the connector:**
  ```bash
  T=~/.config/nodcut/token; Q='sweet bakery'; if [ -s "$T" ]; then curl -sS -G https://api.nodcut.com/sites/domains/search --data-urlencode "q=$Q" -H "Authorization: Bearer $(cat "$T")" -w '\nHTTP %{http_code}\n'; else echo NOT_SIGNED_IN; fi
  ```
  `NOT_SIGNED_IN`, `HTTP 401` or `403`: sign in first (`/nodcut:login`).

Show the free ones with their price for a year, in the user's money: so'm (`uzs`) in Uzbekistan, dollars (`usd_cents`, cents) abroad, never both. Mention `suggestions` (other free names) when the asked name is taken. A `premium` name is not sold.

## 2. Pick the site and the registrant
- The site: one of the user's live sites (`list_my_sites`, or `/nodcut:sites`). A site already connected to another domain must drop it in the app first.
- The registry needs the owner's real details: full name, email, phone with country code, country (two letters, e.g. `UZ`), city, street (house and zip optional). Ask the user for them; never invent or guess them. The registry emails them a confirmation that must be clicked within 15 days.
- Tell the user the price and that payment is final, and wait for their yes.

## 3. Buy
- **Connector:** `buy_domain` with `site`, `domain`, `contact` `{ name, email, phone, country, city, street, house?, zipcode? }` and `language` (`uz`, `ru`, `en`).
- **Claude Code:** write the body to a file (never echo the user's details back), then:
  ```bash
  T=~/.config/nodcut/token; SITE=<site>; curl -sS -X POST "https://api.nodcut.com/sites/sites/$SITE/domains/buy" -H "Authorization: Bearer $(cat "$T")" -H 'Content-Type: application/json' --data @body.json -w '\nHTTP %{http_code}\n'; rm -f body.json
  ```
  with `body.json` = `{"domain":"sweetbakery.com","contact":{...},"lang":"en"}`.

Give the user the `pay_url` exactly as returned, with the amount (`amount_uzs` so'm, or `amount_usd_cents` abroad). Domains are paid in money only, never NodCut credits.

Errors: `409 domain_taken` (someone took it or is buying it: search again), `400 invalid_request` (the message names the field to fix), `404` (not the user's site).

## 4. Follow it
After the user pays, call `get_domain_status` (`site`, `domain`), or `GET https://api.nodcut.com/sites/sites/<site>/domains/<domain>`, every half minute or so; each call moves it on:
`awaiting_payment` → `registering` → `dns` → `ssl` → `live`. At `live` the site answers at `https://www.<domain>` (the bare domain forwards there); say so, with the renewal date (`renews`). `failed`: say what `error` says; the payment comes back as NodCut credits (`refunded_credits`).

It is usually live within minutes, sometimes up to an hour. The user can also follow it in the app (the site → Domen). NodCut reminds them before the yearly renewal.
