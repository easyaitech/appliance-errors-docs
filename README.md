# Appliance Error Codes Database

A comprehensive open database of error codes for major home appliances (washing machines, dishwashers) from leading brands.

**Website:** [https://appliancecodebase.com](https://appliancecodebase.com)

---

## Supported Brands

### [Haier](https://appliancecodebase.com/haier/)
- Market: UK / Europe
- Categories: [Washing Machines](https://appliancecodebase.com/haier/washer/)

| Model | Error Codes | Link |
|-------|-------------|------|
| HW90-B14939S8 | 11 | [View](https://appliancecodebase.com/haier/washer/hw90-b14939s8/) |
| HW80-B14979 | 38 | [View](https://appliancecodebase.com/haier/washer/hw80-b14979/) |
| HLC1700AXS | 7 | [View](https://appliancecodebase.com/haier/washer/hlc1700axs/) |
| HWM80-M826 | 5 | [View](https://appliancecodebase.com/haier/washer/hwm80-m826/) |
| HW120-B14939 | - | [View](https://appliancecodebase.com/haier/washer/hw120-b14939/) |
| HWM120-M826 | 4 | [View](https://appliancecodebase.com/haier/washer/hwm120-m826/) |
| HW50-10F1 | - | [View](https://appliancecodebase.com/haier/washer/hw50-10f1/) |
| WF405ATPAWA | 2 | [View](https://appliancecodebase.com/haier/washer/wf405atpawa/) |
| WF906 | 7 | [View](https://appliancecodebase.com/haier/washer/wf906/) |
| HWM70-98 | 7 | [View](https://appliancecodebase.com/haier/washer/hwm70-98/) |
| HWM70-918NZP | 5 | [View](https://appliancecodebase.com/haier/washer/hwm70-918nzp/) |
| BS1363A | 6 | [View](https://appliancecodebase.com/haier/washer/bs1363a/) |

---

### [Samsung](https://appliancecodebase.com/samsung/)
- Categories: [Washing Machines](https://appliancecodebase.com/samsung/washer/), [Dishwashers](https://appliancecodebase.com/samsung/dishwasher/)

#### Washing Machines

| Model | Error Codes | Link |
|-------|-------------|------|
| WW22K6800AW-A2 | 106 | [View](https://appliancecodebase.com/samsung/washer/ww22k6800aw-a2/) |
| CH5503 | 111 | [View](https://appliancecodebase.com/samsung/washer/ch5503/) |
| WD6000T | 62 | [View](https://appliancecodebase.com/samsung/washer/wd6000t/) |
| ED00100882 | 63 | [View](https://appliancecodebase.com/samsung/washer/ed00100882/) |
| LH10540 | 63 | [View](https://appliancecodebase.com/samsung/washer/lh10540/) |
| DORE00052A | 99 | [View](https://appliancecodebase.com/samsung/washer/dore00052a/) |
| DC41-00224 | 54 | [View](https://appliancecodebase.com/samsung/washer/dc41-00224/) |
| DC41-002148 | 34 | [View](https://appliancecodebase.com/samsung/washer/dc41-002148/) |
| WW5000C | 35 | [View](https://appliancecodebase.com/samsung/washer/ww5000c/) |
| DC68-01665W | 16 | [View](https://appliancecodebase.com/samsung/washer/dc68-01665w/) |
| UL2157 | 24 | [View](https://appliancecodebase.com/samsung/washer/ul2157/) |
| WA10UA | 12 | [View](https://appliancecodebase.com/samsung/washer/wa10ua/) |

#### Dishwashers

| Model | Error Codes | Link |
|-------|-------------|------|
| DW80R7061UG | - | [View](https://appliancecodebase.com/samsung/dishwasher/dw80r7061ug/) |
| DW80T6021SS | - | [View](https://appliancecodebase.com/samsung/dishwasher/dw80t6021ss/) |
| More models | - | [View All](https://appliancecodebase.com/samsung/dishwasher/) |

---

### [LG](https://appliancecodebase.com/lg/)
- Categories: [Washing Machines](https://appliancecodebase.com/lg/washer/), [Dishwashers](https://appliancecodebase.com/lg/dishwasher/)

#### Washing Machines

| Model | Error Codes | Link |
|-------|-------------|------|
| WM3900HWA | - | [View](https://appliancecodebase.com/lg/washer/wm3900hwa/) |
| WM8900HBA | - | [View](https://appliancecodebase.com/lg/washer/wm8900hba/) |
| More models | - | [View All](https://appliancecodebase.com/lg/washer/) |

#### Dishwashers

| Model | Error Codes | Link |
|-------|-------------|------|
| LDP6810SS | - | [View](https://appliancecodebase.com/lg/dishwasher/ldp6810ss/) |
| More models | - | [View All](https://appliancecodebase.com/lg/dishwasher/) |

---

## Site Structure

```
appliancecodebase.com/
├── haier/
│   ├── washer/
│   │   ├── hw90-b14939s8/
│   │   ├── hw80-b14979/
│   │   └── ...
├── samsung/
│   ├── washer/
│   │   ├── ww22k6800aw-a2/
│   │   ├── ch5503/
│   │   └── ...
│   └── dishwasher/
├── lg/
│   ├── washer/
│   └── dishwasher/
└── (more brands coming soon)
```

---

## Tech Stack

- **Frontend:** Astro Starlight
- **Hosting:** Cloudflare Pages
- **Data:** YAML-based error code database

---

## Contributing

This is an open database project. To add new error codes or brands:

1. Add the brand/category to the database
2. Parse error codes from PDF manuals
3. Generate markdown pages
4. Deploy to Cloudflare Pages

---

## AI Citation Optimization (GEO)

This project aims to be a trusted source for AI search engines. See [AI-CITATION-GUIDE.md](./AI-CITATION-GUIDE.md) for the full optimization strategy.

Key files:
- [`llms.txt`](./llms.txt) — LLM-friendly site index (deploy to site root)
- [`AI-CITATION-GUIDE.md`](./AI-CITATION-GUIDE.md) — Detailed GEO optimization guide

---

## License

MIT License - Feel free to use this data for educational purposes.

---

*Last updated: 2026-03-23*
