# PrepTrac

**An Advanced Preparedness Inventory Tracker**

We build tools to help you know what you have, where it is, when it expires, and how many days of food your household can cover.

---

## Our Project

### [PrepTrac](https://github.com/PrepTrac/preptrac) — Track your preparedness in one place

PrepTrac helps you organize food, water, ammo, medical supplies, tools, and more—by category and location—so you can see your full picture at a glance and keep everything up to date.

**Highlights:**

| Feature | Description |
|--------|-------------|
| **Dashboard** | Water (gallons/days), fuel & energy (gallons → kWh → battery), days of food, ammo, expirations, and category progress toward goals |
| **Inventory** | Add items with quantity, unit, calories per unit (food), category, location; filter and export to CSV or JSON |
| **Household** | Add members (age, weight, height, sex); app estimates daily calories and computes **days of food** your pantry can cover |
| **Locations** | View everything by place (Home, Garage, Bug-out Bag, etc.) and consumption from that spot |
| **Activity** | Log consume/add; totals update; review history with charts and filters |
| **Calendar** | Expirations, maintenance, and rotations in one view |
| **Import/Export** | CSV template and bulk upload; export with simple date formats |

No sign-in required. Run with Docker or locally (Node.js 18+).

```bash
# Docker (recommended)
docker compose up -d
# → http://localhost:8008

# Or locally
npm install && cp .env.example .env && npm run db:push && npm run dev
# → http://localhost:3000
```

**Demo:** [preptrac-demo.hardenedsite.us](https://preptrac-demo.hardenedsite.us)

---

## Get involved

- **Use it** — Clone or fork [PrepTrac/preptrac](https://github.com/PrepTrac/preptrac), follow [QUICKSTART](https://github.com/PrepTrac/preptrac/blob/main/QUICKSTART.md), and run with Docker or locally.
- **Contribute** — See [CONTRIBUTING](https://github.com/PrepTrac/preptrac/blob/main/CONTRIBUTING.md) for branch workflow, PRs, and version upgrades.
- **Support** — [Buy me a coffee](https://buymeacoffee.com/hardenedsite) if you find PrepTrac useful.

---

## License

PrepTrac is licensed under the [GNU Affero General Public License v3.0 (AGPL-3.0)](https://github.com/PrepTrac/preptrac/blob/main/LICENSE).
