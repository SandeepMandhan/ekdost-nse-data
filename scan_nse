"""EkDost scanners: runs after fetch_nse.py, on the files already in this repository.

  scans/scans.json        today's matches for each scanner, with reasons, suggested entry / stop / target, and how each
                          scanner did over the last two years ("past results")
  meta/fundamentals.json  company figures from Screener.in for Nifty 500 shares (refreshed a batch at a time, each share
                          about once a week): P/E, ROE, ROCE, debt, 3-year sales and profit growth

Shares scanned: the Nifty 500 (meta/nifty500.csv), EQ series only, average turnover of at least Rs 1 crore a day and a price
of at least Rs 20. Prices are adjusted for splits and bonus issues using NSE's own previous-close figure.
Nothing here is advice: the scanners only find shares that match a pattern; the past-results figures show how often that
pattern worked before.
"""
import csv, datetime as dt, json, math, os, re, statistics, sys, time
from collections import deque

NOW = dt.datetime.now(dt.timezone.utc).replace(tzinfo=None) + dt.timedelta(hours=5, minutes=30)
TODAY = NOW.date()
MANUAL = os.environ.get("GITHUB_EVENT_NAME", "") in ("workflow_dispatch", "")
FUND_BATCH = int(os.environ.get("FUND_BATCH", "520" if MANUAL else "80"))
MIN_TURNOVER = 1e7          # Rs 1 crore a day
MIN_PRICE = 20.0
os.makedirs("scans", exist_ok=True)
os.makedirs("meta", exist_ok=True)


def fnum(x):
    try:
        v = float(str(x).replace(",", "").strip())
        return v if math.isfinite(v) else None
    except Exception:
        return None


# ---------------------------------------------------------------- universe -----
def read_csv(path):
    try:
        with open(path, newline="") as f:
            return list(csv.DictReader(f))
    except Exception:
        return []

N500 = {r["symbol"].strip().upper(): r.get("industry", "").strip() for r in read_csv("meta/nifty500.csv") if r.get("symbol")}
IND = {r["symbol"].strip().upper(): r.get("industry", "").strip() for r in read_csv("meta/industry.csv") if r.get("symbol")}
IND.update({k: v for k, v in N500.items() if v})
RENAME = {}
try:
    for o, n, d, _ in json.load(open("meta/changes.json")).get("symbols", []):
        RENAME[o.upper()] = n.upper()
except Exception:
    pass

def final_sym(s):
    seen = 0
    while s in RENAME and seen < 5:
        s = RENAME[s]; seen += 1
    return s

try:
    DATES = sorted(json.load(open("bhav/index.json")).get("dates", []))
except Exception:
    DATES = []
DATES = [d for d in DATES if os.path.exists("bhav/sec_bhavdata_full_%s.csv" % dt.date.fromisoformat(d).strftime("%d%m%Y"))]
if len(DATES) < 60:
    print("scanners: not enough daily files yet (%d)" % len(DATES)); sys.exit(0)
LAST = DATES[-1]


# ---------------------------------------------------------------- fundamentals (Screener.in, rolling batch) -----
FPATH = "meta/fundamentals.json"
try:
    FUND = json.load(open(FPATH))
except Exception:
    FUND = {}

def strip_html(s):
    return re.sub(r"\s+", " ", re.sub(r"<[^>]+>", " ", s or "").replace("&nbsp;", " ").replace("&amp;", "&")).strip()

def parse_screener(html):
    out = {}
    m = re.search(r'id="top-ratios"(.*?)</ul>', html, re.S)
    want = {"stock p/e": "pe", "roce": "roce", "roe": "roe", "market cap": "mcap", "book value": "bv", "dividend yield": "dy"}
    if m:
        for li in re.findall(r"<li.*?</li>", m.group(1), re.S):
            nm = re.search(r'class="name"[^>]*>(.*?)</span>', li, re.S)
            vv = re.search(r'class="number"[^>]*>(.*?)</span>', li, re.S)
            if nm and vv:
                k = want.get(strip_html(nm.group(1)).lower())
                if k:
                    out[k] = fnum(strip_html(vv.group(1)))
    # "Compounded Sales Growth", "Compounded Profit Growth", "Return on Equity": 10 / 5 / 3 years, TTM / last year
    for tb in re.findall(r'<table class="ranges-table">(.*?)</table>', html, re.S):
        title = strip_html((re.search(r"<th[^>]*>(.*?)</th>", tb, re.S) or [None, ""])[1]).lower()
        key = "sales" if "sales growth" in title else "profit" if "profit growth" in title else "roe" if "return on equity" in title else None
        if not key:
            continue
        for a, b in re.findall(r"<td>(.*?)</td>\s*<td>(.*?)</td>", tb, re.S):
            lab = strip_html(a).lower()
            v = fnum(strip_html(b).replace("%", ""))
            if lab.startswith("3 years"):
                out[key + "3"] = v
            elif lab.startswith("5 years"):
                out[key + "5"] = v
            elif lab.startswith("ttm") or lab.startswith("last year"):
                out[key + "1"] = v
    # balance sheet: latest borrowings and equity (capital + reserves)
    m = re.search(r'id="balance-sheet"(.*?)</table>', html, re.S)
    if m:
        rows = {}
        for tr in re.findall(r"<tr[^>]*>(.*?)</tr>", m.group(1), re.S):
            cells = [strip_html(c) for c in re.findall(r"<td[^>]*>(.*?)</td>", tr, re.S)]
            if len(cells) > 2:
                nm = cells[0].replace("+", "").strip().lower()
                vals = [fnum(c) for c in cells[1:]]
                vals = [v for v in vals if v is not None]
                if vals:
                    rows[nm] = vals[-1]
        cap, res, bor = rows.get("equity capital"), rows.get("reserves"), rows.get("borrowings")
        if cap is not None and res is not None:
            eq = cap + res
            out["equity"] = eq
            if bor is not None:
                out["debt"] = bor
                out["de"] = round(bor / eq, 2) if eq > 0 else None
    return out

def refresh_fundamentals():
    if not N500:
        return "no Nifty 500 list"
    try:
        import requests
    except Exception:
        return "requests missing"
    s = requests.Session()
    s.headers.update({"User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0 Safari/537.36"})
    stale = (TODAY - dt.timedelta(days=6)).isoformat()
    todo = sorted([x for x in N500 if FUND.get(x, {}).get("at", "") < stale], key=lambda x: FUND.get(x, {}).get("at", ""))[:FUND_BATCH]
    got = blocked = 0
    for sym in todo:
        try:
            r = s.get("https://www.screener.in/company/%s/" % sym, timeout=30)
        except Exception:
            r = None
        if r is None or r.status_code in (403, 429):
            blocked += 1
            if blocked >= 3:
                print("Screener.in is limiting requests: stopping this batch"); break
            time.sleep(20); continue
        if r.status_code == 200:
            f = parse_screener(r.text)
            if f:
                f["at"] = TODAY.isoformat(); FUND[sym] = f; got += 1
        elif r.status_code == 404:
            FUND[sym] = {"at": TODAY.isoformat(), "missing": 1}
        time.sleep(1.6)
    json.dump(FUND, open(FPATH, "w"), separators=(",", ":"))
    have = sum(1 for x in N500 if FUND.get(x, {}).get("pe") is not None or FUND.get(x, {}).get("roe") is not None)
    print("fundamentals: fetched %d now, have %d of %d" % (got, have, len(N500)))
    return "ok (%d of %d shares)" % (have, len(N500)) if not blocked or got else "blocked"

FUND_STATUS = refresh_fundamentals()

# Skip the heavy part when nothing changed since the last scan (the evening runs repeat until NSE publishes).
try:
    prev = json.load(open("scans/scans.json"))
except Exception:
    prev = {}
if not MANUAL and prev.get("date") == LAST and prev.get("fund_at") == max([v.get("at", "") for v in FUND.values()] or [""]):
    print("scanners: already up to date for", LAST); sys.exit(0)


# ---------------------------------------------------------------- price history -----
universe = set(N500) if len(N500) > 400 else None
H = {}          # sym -> {d: [o,h,l,c,prev,vol,dq,dp,vwap]}
for d in DATES:
    p = "bhav/sec_bhavdata_full_%s.csv" % dt.date.fromisoformat(d).strftime("%d%m%Y")
    try:
        rd = csv.reader(open(p))
        head = [h.strip().upper() for h in next(rd)]
        ix = {k: head.index(k) for k in ("SYMBOL", "SERIES", "OPEN_PRICE", "HIGH_PRICE", "LOW_PRICE", "CLOSE_PRICE", "PREV_CLOSE",
                                         "TTL_TRD_QNTY", "DELIV_QTY", "DELIV_PER", "AVG_PRICE") if k in head}
    except Exception:
        continue
    for f in rd:
        if len(f) < len(head) or f[ix["SERIES"]].strip() != "EQ":
            continue
        sym = final_sym(f[ix["SYMBOL"]].strip().upper())
        if universe is not None and sym not in universe:
            continue
        g = lambda k: fnum(f[ix[k]]) if k in ix else None
        c = g("CLOSE_PRICE")
        if not c or c <= 0:
            continue
        o, hi, lo = g("OPEN_PRICE") or c, g("HIGH_PRICE") or c, g("LOW_PRICE") or c
        H.setdefault(sym, {})[d] = [o, hi, lo, c, g("PREV_CLOSE"), g("TTL_TRD_QNTY") or 0.0, g("DELIV_QTY"), g("DELIV_PER"), g("AVG_PRICE")]

if universe is None:            # no Nifty 500 list yet: take the 500 most traded EQ shares of the last 6 months
    tv = {s: sum(v[3] * v[5] for d, v in L.items() if d >= DATES[max(0, len(DATES) - 126)]) for s, L in H.items()}
    keep = set(sorted(tv, key=tv.get, reverse=True)[:500])
    H = {s: L for s, L in H.items() if s in keep}

DI = {d: i for i, d in enumerate(DATES)}
ND = len(DATES)


class S:  # one share's adjusted series on the common date axis (None where it did not trade)
    pass

def build(sym, L):
    x = S(); x.sym = sym
    n = ND
    x.o, x.h, x.l, x.c, x.v, x.dp, x.vw = [None] * n, [None] * n, [None] * n, [None] * n, [0.0] * n, [None] * n, [None] * n
    ds = sorted(L)
    # split / bonus adjustment: NSE's PREV_CLOSE on the ex-date is already adjusted, so prev / yesterday's close gives the ratio
    fac = {}
    run = 1.0
    for k in range(len(ds) - 1, 0, -1):
        r_ = L[ds[k]][4]; c0 = L[ds[k - 1]][3]
        fac[ds[k]] = run
        if r_ and c0 and abs(r_ / c0 - 1) > 0.03:
            run *= r_ / c0
    fac[ds[0]] = run
    for d in ds:
        i = DI[d]; o, hi, lo, c, pv, vol, dq, dp, vw = L[d]; f = fac[d]
        x.o[i], x.h[i], x.l[i], x.c[i] = o * f, hi * f, lo * f, c * f
        x.v[i] = vol / f if f else vol
        x.dp[i] = dp
        x.vw[i] = vw * f if vw else None
    return x

SH = {s: build(s, L) for s, L in H.items() if len(L) >= 60}
del H
print("shares with history:", len(SH), "days:", ND, "latest:", LAST)


# ---------------------------------------------------------------- indicators -----
def ffill(a):
    out, last = [], None
    for v in a:
        if v is not None:
            last = v
        out.append(last)
    return out

def sma(a, n):
    out = [None] * len(a); s = 0.0; q = deque()
    for i, v in enumerate(a):
        if v is None:
            continue
        q.append(v); s += v
        if len(q) > n:
            s -= q.popleft()
        if len(q) == n:
            out[i] = s / n
    return out

def ema(a, n):
    out = [None] * len(a); k = 2.0 / (n + 1); e = None; cnt = 0
    for i, v in enumerate(a):
        if v is None:
            continue
        cnt += 1
        e = v if e is None else e + k * (v - e)
        if cnt >= n:
            out[i] = e
    return out

def rsi(a, n):
    out = [None] * len(a); ag = al = None; prev = None; cnt = 0; gs = ls = 0.0
    for i, v in enumerate(a):
        if v is None:
            continue
        if prev is not None:
            ch = v - prev; g, l_ = max(ch, 0.0), max(-ch, 0.0); cnt += 1
            if ag is None:
                gs += g; ls += l_
                if cnt == n:
                    ag, al = gs / n, ls / n
            else:
                ag = (ag * (n - 1) + g) / n; al = (al * (n - 1) + l_) / n
            if ag is not None:
                out[i] = 100.0 if al == 0 else 100 - 100 / (1 + ag / al)
        prev = v
    return out

def atr(x, n=14):
    out = [None] * ND; a = None; prev = None; cnt = 0; s = 0.0
    for i in range(ND):
        if x.c[i] is None:
            continue
        tr = x.h[i] - x.l[i] if prev is None else max(x.h[i] - x.l[i], abs(x.h[i] - prev), abs(x.l[i] - prev))
        cnt += 1
        if a is None:
            s += tr
            if cnt == n:
                a = s / n
        else:
            a = (a * (n - 1) + tr) / n
        out[i] = a; prev = x.c[i]
    return out

def roll(a, n, fn):          # rolling max / min over the last n traded values (excluding today when shift=1)
    out = [None] * len(a); q = deque(); idx = 0; vals = []
    for i, v in enumerate(a):
        if v is None:
            continue
        vals.append((i, v))
    dq_ = deque()
    for j, (i, v) in enumerate(vals):
        while dq_ and (dq_[-1][1] <= v if fn == "max" else dq_[-1][1] >= v):
            dq_.pop()
        dq_.append((j, v))
        while dq_[0][0] <= j - n:
            dq_.popleft()
        if j >= n - 1:
            out[i] = dq_[0][1]
    return out

def shift_prev(a):           # value on the previous traded day
    out = [None] * len(a); last = None
    for i, v in enumerate(a):
        out[i] = last
        if v is not None:
            last = v
    return out

def back(a, i, k):           # value k traded days before index i
    j = i; cnt = 0
    while j > 0 and cnt < k:
        j -= 1
        if a[j] is not None:
            cnt += 1
    return a[j] if cnt == k else None

def std(a, n):
    out = [None] * len(a); q = deque(); s = s2 = 0.0
    for i, v in enumerate(a):
        if v is None:
            continue
        q.append(v); s += v; s2 += v * v
        if len(q) > n:
            u = q.popleft(); s -= u; s2 -= u * u
        if len(q) == n:
            out[i] = math.sqrt(max(0.0, s2 / n - (s / n) ** 2))
    return out

# market: equal-weight Nifty 500 index from daily median moves
med = [0.0] * ND
for i in range(1, ND):
    ch = [x.c[i] / x.c[i - 1] - 1 for x in SH.values() if x.c[i] is not None and x.c[i - 1] is not None]
    med[i] = statistics.median(ch) if ch else 0.0
BENCH = [100.0] * ND
for i in range(1, ND):
    BENCH[i] = BENCH[i - 1] * (1 + med[i])

def ret(a, i, k):            # k market days back, on the forward-filled close (fast)
    if i - k < 0 or a[i] is None or not a[i - k]:
        return None
    return a[i] / a[i - k] - 1

for x in SH.values():
    c = x.c
    x.s20, x.s50, x.s150, x.s200 = sma(c, 20), sma(c, 50), sma(c, 150), sma(c, 200)
    x.e20 = ema(c, 20)
    x.r14, x.r2 = rsi(c, 14), rsi(c, 2)
    x.atr = atr(x)
    x.v20 = shift_prev(sma(x.v, 20))                 # average volume of the 20 days before today
    x.dp20 = shift_prev(sma(x.dp, 20)) if any(v is not None for v in x.dp) else [None] * ND
    x.hi252, x.lo252 = roll(x.h, 252, "max"), roll(x.l, 252, "min")
    x.hi55p, x.hi20p, x.lo20p = shift_prev(roll(x.h, 55, "max")), shift_prev(roll(x.h, 20, "max")), shift_prev(roll(x.l, 20, "min"))
    sd = std(c, 20)
    x.bbw = [(4 * sd[i] / x.s20[i]) if sd[i] is not None and x.s20[i] else None for i in range(ND)]
    x.bbwmin = roll(x.bbw, 126, "min")
    tv = [c[i] * x.v[i] if c[i] is not None else None for i in range(ND)]
    x.tv20 = sma(tv, 20)
    x.ind = IND.get(x.sym, "")
    # relative-strength line vs the market
    x.rsl = [c[i] / BENCH[i] if c[i] is not None else None for i in range(ND)]
    x.rslhi = roll(x.rsl, 126, "max")
    x.cf = ffill(c)
    x.r63 = [ret(x.cf, i, 63) if c[i] is not None else None for i in range(ND)]

# strength rank (0-100) each day: 40% last 3 months, 20% each for 6, 9 and 12 months (a common "relative strength" mix)
RSR = {s: [None] * ND for s in SH}
for i in range(ND):
    sc = []
    for s, x in SH.items():
        if x.c[i] is None:
            continue
        r = [ret(x.cf, i, k) for k in (63, 126, 189, 252)]
        if r[0] is None:
            continue
        w = 0.4 * r[0] + 0.2 * sum(v if v is not None else r[0] for v in r[1:])
        sc.append((w, s))
    sc.sort()
    for k, (_, s) in enumerate(sc):
        RSR[s][i] = round(100.0 * k / max(1, len(sc) - 1))
# industry median 3-month return each day
INDR = {}
for i in range(ND):
    g = {}
    for x in SH.values():
        if x.r63[i] is not None and x.ind:
            g.setdefault(x.ind, []).append(x.r63[i])
    INDR[i] = {k: statistics.median(v) for k, v in g.items() if len(v) >= 3}
BENCH63 = [BENCH[i] / BENCH[i - 63] - 1 if i >= 63 else None for i in range(ND)]


# ---------------------------------------------------------------- events, deals, insiders, pledges, F&O -----
def results_dates():
    out = {}
    for r in read_csv("events/events.csv"):
        if r.get("kind") == "board" and re.search(r"result", r.get("text", ""), re.I):
            out.setdefault(final_sym(r["symbol"].upper()), []).append(r["date"])
    for r in read_csv("announcements/ann.csv"):
        if re.search(r"financial result", (r.get("subject", "") + " " + r.get("text", "")), re.I):
            out.setdefault(final_sym(r["symbol"].upper()), []).append(r["date"])
    return out
RES = results_dates()
NEXTRES = {s: min([d for d in L if d > LAST] or [""]) for s, L in RES.items()}

PLEDGE = {}
for r in read_csv("pledge/pledge.csv"):
    v = fnum(r.get("pledged_pct_of_promoter"))
    if v is not None:
        PLEDGE[final_sym(r["symbol"].upper())] = v

FUNDS = re.compile(r"MUTUAL FUND|\bMF\b|ASSET MANAGEMENT|\bAMC\b|INSURANCE|LIFE INSURANCE|\bLIC\b|PENSION|PROVIDENT|SOVEREIGN|"
                   r"GOVERNMENT OF|MONETARY AUTHORITY|INVESTMENT TRUST|\bFUND\b|FUNDS\b", re.I)
PROMO = re.compile(r"promoter", re.I)
INS, DEALS = {}, {}
for r in read_csv("insider/insider.csv"):
    if r.get("side") == "BUY" and PROMO.search(r.get("role", "")) and not re.search(r"pledge|invoc|revoc|gift|inherit|transmission|esop|allot", r.get("type", ""), re.I):
        INS.setdefault(final_sym(r["symbol"].upper()), []).append((r["date"], fnum(r.get("value")) or 0.0, r.get("who", "")))
for r in read_csv("deals/deals.csv"):
    if r.get("side") == "BUY" and FUNDS.search(r.get("client", "")):
        q, p = fnum(r.get("qty")) or 0, fnum(r.get("price")) or 0
        DEALS.setdefault(final_sym(r["symbol"].upper()), []).append((r["date"], q * p, r.get("client", "").replace(";", ",")))

FO = {}
try:
    fo_days = sorted(json.load(open("fo/index.json")).get("dates", []))
except Exception:
    fo_days = []
for d in fo_days:
    for r in read_csv("fo/%s.csv" % d):
        FO.setdefault(r["symbol"].upper(), {})[d] = (fnum(r.get("fut_close")), fnum(r.get("fut_oi")) or 0.0)


# ---------------------------------------------------------------- scanners -----
# Each returns None, or (strength 0..1, tags, entry, stop, note). Entry is the price to buy above (or the close);
# stop is where the idea is wrong. Target is 2x the risk.
def up_close(x, i):
    rng = x.h[i] - x.l[i]
    return (x.c[i] - x.l[i]) / rng if rng > 0 else 0.5

def fmt(v):
    return ("%.0f" % v) if v >= 1000 else ("%.1f" % v)

def sc_pullback(x, i):
    c, s50, s200, e20 = x.c[i], x.s50[i], x.s200[i], x.e20[i]
    if None in (s50, s200, e20, x.r14[i], x.hi20p[i]) or not (c > s200 and s50 > s200):
        return None
    near = min(abs(c / e20 - 1), abs(c / s50 - 1))
    r0, r1 = x.r14[i], back(x.r14, i, 1)
    if near > 0.02 or not (40 <= r0 <= 52) or r1 is None or r0 <= r1:
        return None
    if c > x.hi20p[i] * 0.97:
        return None                                   # not a real dip
    v3 = [v for v in (x.v[i], back(x.v, i, 1), back(x.v, i, 2)) if v is not None]
    if not x.v20[i] or sum(v3) / len(v3) > x.v20[i]:
        return None                                   # sellers not easing off
    lo5 = min(v for v in (x.l[i], back(x.l, i, 1), back(x.l, i, 2), back(x.l, i, 3), back(x.l, i, 4)) if v is not None)
    stop = min(lo5, s50 * 0.98)
    which = "20-day" if abs(c / e20 - 1) <= abs(c / s50 - 1) else "50-day"
    return (1 - near / 0.02, ["Above 200 DMA", "At %s avg" % which, "RSI %.0f ↑" % r0, "Vol drying %.1f×" % (sum(v3) / len(v3) / x.v20[i])],
            x.h[i], stop, "Dipped %.0f%% from its 20-day high to the %s average; RSI turning up." % ((1 - c / x.hi20p[i]) * 100, which))

def sc_breakout(x, i):
    c = x.c[i]
    if None in (x.hi55p[i], x.hi20p[i], x.lo20p[i], x.v20[i], x.atr[i]) or not x.v20[i]:
        return None
    if c <= x.hi55p[i]:
        return None
    base = x.hi20p[i] / x.lo20p[i] - 1
    vx = x.v[i] / x.v20[i]
    if base > 0.15 or vx < 2:
        return None
    if x.dp[i] is not None and x.dp20[i] and x.dp[i] < x.dp20[i]:
        return None
    if up_close(x, i) < 0.5:
        return None
    stop = max(x.lo20p[i], x.hi55p[i] - x.atr[i])
    tags = ["New 55-day high", "Base %.0f%% tight" % (base * 100), "Vol %.1f×" % vx]
    if x.dp[i] is not None:
        tags.append("Delivery %.0f%%" % x.dp[i])
    return (min(1, (vx - 2) / 3 + (0.15 - base) / 0.3), tags, c, stop,
            "Closed above its 55-day high (%s) after a %d-day base, on %.1f× normal volume." % (fmt(x.hi55p[i]), 20, vx))

def sc_tight(x, i):
    c = x.c[i]
    if None in (x.bbw[i], x.bbwmin[i], x.hi252[i]) or c < x.hi252[i] * 0.90:
        return None
    rngs = [(x.h[j] - x.l[j]) for j in range(max(0, i - 15), i + 1) if x.c[j] is not None][-7:]
    if len(rngs) < 7 or (x.h[i] - x.l[i]) > min(rngs) + 1e-9:
        return None
    if x.bbw[i] > x.bbwmin[i] * 1.05:
        return None
    if x.s50[i] is None or c < x.s50[i]:
        return None
    return (1 - (x.hi252[i] - c) / (x.hi252[i] * 0.10), ["Narrowest day of 7", "Bands tightest in 6 mo", "%.0f%% from 52w high" % ((1 - c / x.hi252[i]) * 100)],
            x.h[i], x.l[i], "Quiet, tight trading just under the 52-week high (%s): a move often follows. Watch for a break above %s." % (fmt(x.hi252[i]), fmt(x.h[i])))

def sc_delivery(x, i):
    if x.dp20[i] is None:
        return None
    days = [i]
    j = i
    for _ in range(2):
        j -= 1
        while j > 0 and x.c[j] is None:
            j -= 1
        days.append(j)
    if any(x.dp[k] is None for k in days) or any(x.dp[k] < 1.5 * x.dp20[days[-1]] for k in days):
        return None
    c3 = back(x.c, i, 3)
    if c3 is None or x.c[i] <= c3 or up_close(x, i) < 0.7:
        return None
    if x.v20[i] and x.v[i] < 0.8 * x.v20[i]:
        return None
    avg = sum(x.dp[k] for k in days) / 3
    lo = min(x.l[k] for k in days)
    return (min(1, (avg / x.dp20[days[-1]] - 1.5) / 1.5), ["Delivery %.0f%% (normal %.0f%%)" % (avg, x.dp20[days[-1]]), "3 days in a row", "Up %.1f%%" % ((x.c[i] / c3 - 1) * 100), "Closed near high"],
            x.h[i], lo, "Buyers took delivery of an unusually large share of trades for 3 days while the price rose.")

def sc_wicks(x, i):
    j = i - 1
    while j > 0 and x.c[j] is None:
        j -= 1
    def wick(k):
        body = abs(x.c[k] - x.o[k]); rng = x.h[k] - x.l[k]; lw = min(x.c[k], x.o[k]) - x.l[k]
        return rng > 0 and lw >= 2 * max(body, rng * 0.05) and lw >= 0.5 * rng
    if j <= 0 or not (wick(i) and wick(j)):
        return None
    sup = None
    for nm, a in (("50 DMA", x.s50), ("200 DMA", x.s200)):
        for k in (i, j):
            if a[k] and abs(x.l[k] / a[k] - 1) <= 0.015:
                sup = nm
    if not sup:
        return None
    if x.dp20[i] is not None and not any(x.dp[k] is not None and x.dp[k] >= x.dp20[i] for k in (i, j)):
        return None
    conf = max(x.h[i], x.h[j]); lo = min(x.l[i], x.l[j])
    return (0.6, ["2 long lower wicks", "At %s" % sup] + (["Delivery above normal"] if x.dp20[i] is not None else []), conf, lo,
            "Two days in a row sellers pushed it to the %s and buyers pulled it back. Confirmed only on a close above %s." % (sup, fmt(conf)))

def sc_leader(x, i):
    if x.r63[i] is None or BENCH63[i] is None or x.rslhi[i] is None:
        return None
    im = INDR[i].get(x.ind)
    if x.r63[i] <= BENCH63[i] or (im is not None and x.r63[i] <= im):
        return None
    if x.rsl[i] < x.rslhi[i] * 0.999:
        return None
    if x.s50[i] is None or x.c[i] < x.s50[i]:
        return None
    stop = max(x.s50[i], x.c[i] - 2.5 * (x.atr[i] or 0))
    tags = ["3 mo %+.0f%%" % (x.r63[i] * 100), "Market %+.0f%%" % (BENCH63[i] * 100)]
    if im is not None:
        tags.append("Industry %+.0f%%" % (im * 100))
    tags.append("RS line at 6-mo high")
    return (min(1, (x.r63[i] - BENCH63[i]) / 0.3), tags, x.c[i], stop,
            "Beating the market%s over 3 months, and its strength against the market just hit a 6-month high." % (" and its industry" if im is not None else ""))

def sc_gap(x, i):
    # the gap day was 3 trading days ago; it has held above the gap since
    g = i
    for _ in range(3):
        g -= 1
        while g > 0 and x.c[g] is None:
            g -= 1
    if g <= 1:
        return None
    pg = g - 1
    while pg > 0 and x.c[pg] is None:
        pg -= 1
    if x.c[pg] is None or x.o[g] < x.c[pg] * 1.03 or not x.v20[g] or x.v[g] < 2 * x.v20[g]:
        return None
    if any(x.l[k] is not None and x.l[k] <= x.c[pg] for k in range(g + 1, i + 1)):
        return None
    if x.c[i] < x.c[g] * 0.98:
        return None
    res = any(abs((dt.date.fromisoformat(d) - dt.date.fromisoformat(DATES[g])).days) <= 1 for d in RES.get(x.sym, []))
    gp = (x.o[g] / x.c[pg] - 1) * 100
    return (min(1, gp / 8), ["Gap up %.1f%% on %s" % (gp, DATES[g][5:]), "Vol %.1f×" % (x.v[g] / x.v20[g]), "Held 3 days"] + (["Results day"] if res else []),
            x.h[i], x.c[pg], "Opened %.1f%% higher%s and has stayed above the gap for 3 days." % (gp, " on results day" if res else ""))

def sc_fo(x, i):
    if i != ND - 1:
        return None
    F = FO.get(x.sym)
    if not F or len(F) < 4:
        return None
    ds = sorted(F)[-4:]
    if ds[-1] != DATES[i]:
        return None
    px = [F[d][0] for d in ds]; oi = [F[d][1] for d in ds]
    if None in px or 0 in oi:
        return None
    up = all(px[k] > px[k - 1] for k in (2, 3))
    if not up:
        return None
    oiu = all(oi[k] > oi[k - 1] for k in (2, 3))
    oid = all(oi[k] < oi[k - 1] for k in (2, 3))
    if not (oiu or oid):
        return None
    ch_oi = (oi[3] / oi[1] - 1) * 100
    stop = min(x.l[i], back(x.l, i, 1) or x.l[i], back(x.l, i, 2) or x.l[i])
    return (0.8 if oiu else 0.5, ["Long build-up" if oiu else "Short covering", "Futures %+.1f%%" % ((px[3] / px[1] - 1) * 100), "OI %+.1f%%" % ch_oi],
            x.h[i], stop, ("Price and open interest both rose for 2 days: fresh buying in futures." if oiu else
                           "Price rose while open interest fell for 2 days: sellers closing their positions."))

def sc_oversold(x, i):
    if None in (x.s200[i], x.r2[i], x.atr[i]) or x.c[i] <= x.s200[i] or x.r2[i] >= 10:
        return None
    if x.s50[i] is None or x.s50[i] < x.s200[i]:
        return None
    return ((10 - x.r2[i]) / 10, ["Above 200 DMA", "2-day RSI %.0f" % x.r2[i]], x.c[i], x.c[i] - 2 * x.atr[i],
            "A short, sharp dip in a share that is still in an uptrend; these often bounce within days.")

def sc_stage2(x, i):
    c = x.c[i]
    if None in (x.s150[i], x.s200[i], x.hi252[i], x.lo252[i], RSR[x.sym][i]):
        return None
    s200m = back(x.s200, i, 21)
    if s200m is None or not (c > x.s150[i] > x.s200[i] and x.s200[i] > s200m):
        return None
    if c < 0.75 * x.hi252[i] or c < 1.30 * x.lo252[i] or RSR[x.sym][i] < 70:
        return None
    stop = max(x.s150[i] * 0.98, c - 3 * (x.atr[i] or 0))
    return (RSR[x.sym][i] / 100, ["Above 150 & 200 DMA", "200 DMA rising", "%.0f%% from 52w high" % ((1 - c / x.hi252[i]) * 100), "+%.0f%% from 52w low" % ((c / x.lo252[i] - 1) * 100), "Strength rank %d" % RSR[x.sym][i]],
            c, stop, "A long-term uptrend: above rising 150- and 200-day averages, near its high, among the strongest 30% of shares.")

def sc_steady(x, i):
    c = x.c[i]
    r252 = ret(x.cf, i, 250)
    r126 = ret(x.cf, i, 126)
    if r252 is None or r126 is None or r252 <= 0 or r126 <= 0:
        return None
    r2y = ret(x.cf, i, 495) if i >= 495 else None
    if r2y is not None and r2y <= 0:
        return None
    lo, peak, dd = None, None, 0.0
    for k in range(max(0, i - 251), i + 1):
        if x.c[k] is None:
            continue
        peak = x.c[k] if peak is None else max(peak, x.c[k])
        dd = max(dd, 1 - x.c[k] / peak)
    if dd >= 0.25:
        return None
    rets = [x.c[k] / x.c[k - 1] - 1 for k in range(max(1, i - 251), i + 1) if x.c[k] is not None and x.c[k - 1] is not None]
    if len(rets) < 200:
        return None
    vol = statistics.pstdev(rets) * math.sqrt(250)
    if vol > STEADY_VOL.get(i, 0.30):
        return None
    dps = [x.dp[k] for k in range(max(0, i - 125), i + 1) if x.dp[k] is not None]
    if dps and statistics.mean(dps) < STEADY_DP.get(i, 40):
        return None
    tags = ["1 yr %+.0f%%" % (r252 * 100)] + (["2 yr %+.0f%%" % (r2y * 100)] if r2y is not None else []) + ["Worst fall %.0f%%" % (dd * 100), "Swings %.0f%%/yr" % (vol * 100)]
    if dps:
        tags.append("Delivery %.0f%%" % statistics.mean(dps))
    stop = max(x.s200[i] or 0, c * 0.8)
    return (1 - dd / 0.25, tags, c, stop, "Rose over the last year%s with no fall deeper than %.0f%% and calmer swings than most shares." % (" and two years" if r2y is not None else "", dd * 100))

def sc_promoter(x, i):
    lo_d = (dt.date.fromisoformat(DATES[i]) - dt.timedelta(days=90)).isoformat()
    ins = [t for t in INS.get(x.sym, []) if lo_d < t[0] <= DATES[i]]
    dls = [t for t in DEALS.get(x.sym, []) if lo_d < t[0] <= DATES[i]]
    if not ins and not dls:
        return None
    pl = PLEDGE.get(x.sym)
    if i == ND - 1 and pl is not None and pl > 5:
        return None
    tags = []
    if ins:
        tags.append("Promoter bought ₹%.1f cr" % (sum(t[1] for t in ins) / 1e7) if sum(t[1] for t in ins) else "Promoter bought")
    if dls:
        tags.append("Fund bulk buy ₹%.1f cr" % (sum(t[1] for t in dls) / 1e7))
    if i == ND - 1:
        tags.append("Pledge %s" % ("none" if not pl else "%.1f%%" % pl))
    stop = max(x.lo252[i] or 0, x.c[i] * 0.85) if x.lo252[i] else x.c[i] * 0.85
    who = (ins[-1][2] if ins else dls[-1][2])[:60]
    return (min(1, 0.5 + 0.25 * bool(ins) + 0.25 * bool(dls)), tags, x.c[i], stop,
            "Insiders or large funds bought in the last 90 days (latest: %s)." % who)

def sc_basehigh(x, i):
    c = x.c[i]
    if x.hi252[i] is None or c < 0.95 * x.hi252[i]:
        return None
    seg = [k for k in range(max(0, i - 140), i - 10) if x.c[k] is not None]
    if len(seg) < 110:
        return None
    hi, lo = max(x.h[k] for k in seg), min(x.l[k] for k in seg)
    if hi / lo - 1 > 0.25:
        return None
    return (1 - (hi / lo - 1) / 0.25, ["Within %.0f%% of 52w high" % ((1 - c / x.hi252[i]) * 100), "6-mo base %.0f%% wide" % ((hi / lo - 1) * 100)], max(c, hi), lo,
            "Moved sideways in a %.0f%%-wide range for about 6 months and is now near the top of it." % ((hi / lo - 1) * 100))

def quality(sym):
    f = FUND.get(sym) or {}
    fin = re.search(r"financ|bank|insur|nbfc|capital market", (IND.get(sym, "") or ""), re.I)
    roe = f.get("roe3") if f.get("roe3") is not None else f.get("roe")
    checks = [("ROE", roe, 15, ">="), ("Sales growth 3y", f.get("sales3"), 12, ">="), ("Profit growth 3y", f.get("profit3"), 12, ">=")]
    if not fin:
        checks += [("ROCE", f.get("roce"), 15, ">="), ("Debt/equity", f.get("de"), 0.5, "<=")]
    known = [c for c in checks if c[1] is not None]
    if len(known) < len(checks) - 1:
        return None, f
    ok = all((v >= t) if op == ">=" else (v <= t) for _, v, t, op in known)
    return ok, f

INDPE = {}
for s_, f_ in FUND.items():
    if f_.get("pe") and f_["pe"] > 0 and IND.get(s_):
        INDPE.setdefault(IND[s_], []).append(f_["pe"])
INDPE = {k: statistics.median(v) for k, v in INDPE.items() if len(v) >= 3}

def qtags(f, sym):
    t = []
    fin = re.search(r"financ|bank|insur|nbfc|capital market", (IND.get(sym, "") or ""), re.I)
    if f.get("roe3") is not None or f.get("roe") is not None:
        t.append("ROE %.0f%%" % (f.get("roe3") if f.get("roe3") is not None else f.get("roe")))
    if f.get("roce") is not None and not fin:
        t.append("ROCE %.0f%%" % f["roce"])
    if f.get("de") is not None and not fin:
        t.append("D/E %.2f" % f["de"])
    if fin:
        t.append("Finance co.: debt not checked")
    if f.get("sales3") is not None:
        t.append("Sales 3y %+.0f%%/yr" % f["sales3"])
    if f.get("profit3") is not None:
        t.append("Profit 3y %+.0f%%/yr" % f["profit3"])
    if f.get("pe"):
        m = INDPE.get(IND.get(sym, ""))
        t.append("P/E %.0f" % f["pe"] + (" (industry %.0f)" % m if m else ""))
    return t

def sc_quality(x, i):
    if i != ND - 1:
        return None
    ok, f = quality(x.sym)
    pe = f.get("pe")
    if not ok or not pe or pe <= 0:
        return None
    m = INDPE.get(x.ind)
    if m is not None and pe > m:
        return None
    if m is None and (pe > 40 or (f.get("profit3") and pe / max(f["profit3"], 1) > 2)):
        return None
    stop = max(x.s200[i] or 0, x.c[i] * 0.8) if x.s200[i] and x.c[i] > x.s200[i] else x.c[i] * 0.8
    return (0.7, qtags(f, x.sym), x.c[i], stop, "Strong returns on capital, low debt and steady growth, at a P/E below its industry's.")

def sc_qdip(x, i):
    if i != ND - 1:
        return None
    ok, f = quality(x.sym)
    if not ok or x.hi252[i] is None or x.s200[i] is None:
        return None
    off = 1 - x.c[i] / x.hi252[i]
    if not (0.20 <= off <= 0.35) or x.c[i] < x.s200[i] * 0.95:
        return None
    return (0.7, ["%.0f%% below 52w high" % (off * 100), "Near 200 DMA"] + qtags(f, x.sym), x.c[i], min(x.lo252[i] or x.c[i] * 0.85, x.c[i] * 0.85),
            "A quality company %.0f%% below its high, but still holding around its long-term average." % (off * 100))

STEADY_VOL, STEADY_DP = {}, {}
# medians used by "steady compounders" on the latest day and through the test window (every 5th day, carried forward)
def fill_steady():
    last_v, last_d = 0.30, 40.0
    for i in range(ND):
        if i % 5 == 0 and i >= 252:
            vs, dps = [], []
            for x in SH.values():
                rets = [x.c[k] / x.c[k - 1] - 1 for k in range(i - 251, i + 1) if x.c[k] is not None and x.c[k - 1] is not None]
                if len(rets) >= 200:
                    vs.append(statistics.pstdev(rets) * math.sqrt(250))
                d_ = [x.dp[k] for k in range(i - 125, i + 1) if x.dp[k] is not None]
                if d_:
                    dps.append(statistics.mean(d_))
            if vs:
                last_v = statistics.median(vs)
            if dps:
                last_d = statistics.median(dps)
        STEADY_VOL[i], STEADY_DP[i] = last_v, last_d
fill_steady()

SCANNERS = [
    # id, group, name, function, warm-up days, horizons for past results, what it looks for
    ("pullback", "swing", "Pullback in an uptrend", sc_pullback, 200, (10, 20),
     "Above the 200-day average with the 50-day above the 200-day; dipped to within 2% of the 20- or 50-day average; RSI 40-52 and turning up; volume lower on the dip."),
    ("breakout", "swing", "Breakout with volume", sc_breakout, 60, (10, 20),
     "Closes above its highest point of the last 55 days after a base no more than 15% wide; volume at least 2x normal; delivery above normal; closes in the top half of the day."),
    ("tight", "swing", "Tightening before a move", sc_tight, 252, (10, 20),
     "Narrowest daily range of the last 7 days; Bollinger bands at their tightest in 6 months; within 10% of the 52-week high and above the 50-day average."),
    ("delivery", "swing", "Delivery accumulation", sc_delivery, 40, (10, 20),
     "Delivery % at least 1.5x its 20-day average for 3 days in a row while the price rises, closing near the day's high."),
    ("wicks", "swing", "Long lower wicks at support", sc_wicks, 200, (10, 20),
     "Two days in a row with a lower wick at least twice the body, touching the 50- or 200-day average, with above-normal delivery."),
    ("leader", "swing", "Strength leaders", sc_leader, 130, (10, 20),
     "3-month return beats the Nifty 500 and its industry; its strength line against the market is at a 6-month high; above the 50-day average."),
    ("gap", "swing", "Holding gains after a gap up", sc_gap, 30, (10, 20),
     "Opened at least 3% higher on at least 2x volume three days ago (marked when it was results day) and has not fallen back into the gap since."),
    ("fo", "swing", "F&O long build-up / short covering", sc_fo, 5, (),
     "F&O shares only. Futures price up 2 days in a row with open interest up (fresh buying) or down (short covering)."),
    ("oversold", "swing", "Oversold dip in a strong share", sc_oversold, 200, (5, 10),
     "Above its 200-day average (50-day above 200-day) but the 2-day RSI is under 10."),
    ("stage2", "long", "Stage-2 uptrend", sc_stage2, 252, (20, 60),
     "Above the 150- and 200-day averages, 150 above 200, 200-day rising for a month; within 25% of the 52-week high and 30%+ above the low; strength rank 70+."),
    ("quality", "long", "Quality at a fair price", sc_quality, 0, (),
     "ROE and ROCE 15%+; debt/equity under 0.5 (not checked for banks and finance companies); 3-year sales and profit growth 12%+ a year; P/E below its industry's median."),
    ("steady", "long", "Steady compounders", sc_steady, 252, (20, 60),
     "Up over 1 year (and 2 years where the history allows); worst fall in the year under 25%; calmer than the median share; delivery % above the median."),
    ("promoter", "long", "Promoter & fund buying", sc_promoter, 0, (20, 60),
     "A promoter bought (open market, not gifts or ESOPs) or a fund made a bulk / block buy in the last 90 days; promoter pledge 5% or less."),
    ("qdip", "long", "Quality share on a dip", sc_qdip, 252, (),
     "Passes the quality checks, is 20-35% below its 52-week high, and is at or above 95% of its 200-day average."),
    ("basehigh", "long", "Near a high after a long base", sc_basehigh, 252, (20, 60),
     "Within 5% of its 52-week high after about 6 months moving sideways in a range no more than 25% wide."),
]
NOTEST = {"fo": "Only 20 days of F&O history are kept, too few to test.",
          "quality": "Needs past company results for each date; only today's figures are kept, so it can't be tested.",
          "qdip": "Needs past company results for each date; only today's figures are kept, so it can't be tested."}


def score(x, i, strength):
    rs = RSR[x.sym][i] or 0
    vx = x.v[i] / x.v20[i] if x.v20[i] else 1
    dx = (x.dp[i] / x.dp20[i]) if x.dp[i] is not None and x.dp20[i] else 1
    trend = 1 if (x.s50[i] and x.s200[i] and x.c[i] > x.s50[i] > x.s200[i]) else 0.5 if (x.s200[i] and x.c[i] > x.s200[i]) else 0
    return round(0.30 * rs + 15 * min(vx, 3) / 3 + 15 * min(dx, 2) / 2 + 15 * trend + 25 * max(0, min(1, strength)))


# ---------------------------------------------------------------- past results -----
def liquid(x, i):
    return x.c[i] is not None and x.c[i] >= MIN_PRICE and (x.tv20[i] or 0) >= MIN_TURNOVER

def nxt(x, i):
    j = i + 1
    while j < ND and x.c[j] is None:
        j += 1
    return j if j < ND else None

def fwd(x, i, n):            # entry next day's open, exit n trading days later at the close
    j = nxt(x, i)
    if j is None:
        return None, None
    k, cnt = j, 1
    while cnt < n and k < ND - 1:
        k += 1
        if x.c[k] is not None:
            cnt += 1
    if cnt < n:
        return None, None
    return j, k

def trade(x, i, stop, hz):   # 2R target vs stop, within hz days; returns 'win' / 'loss' / 'open'
    j, k = fwd(x, i, hz)
    if j is None:
        return None
    entry = x.o[j]
    if stop is None or stop >= entry:
        return None
    tgt = entry + 2 * (entry - stop)
    for m in range(j, k + 1):
        if x.c[m] is None:
            continue
        if x.l[m] <= stop:
            return "loss"
        if x.h[m] >= tgt:
            return "win"
    return "open"

def pct(v):
    return round(v * 100, 1)

BT = {}
base_ret = {}
t0 = time.time()
for sid, grp, name, fn, warm, hzs, _ in SCANNERS:
    if not hzs:
        continue
    gap_ = 10 if grp == "swing" else 20
    R = {h: [] for h in hzs}; outc = {"win": 0, "loss": 0, "open": 0}; n = 0; days = set()
    for x in SH.values():
        lastsig = -999
        for i in range(max(warm, 1), ND - 1, 1 if grp == "swing" else 5):
            if x.c[i] is None or not liquid(x, i):
                continue
            try:
                r = fn(x, i)
            except Exception:
                r = None
            if not r:
                continue
            if i - lastsig < gap_:
                continue
            lastsig = i
            j, k = fwd(x, i, hzs[0])
            if j is None:
                continue
            n += 1; days.add(i)
            for h in hzs:
                j, k = fwd(x, i, h)
                if j is not None and x.o[j]:
                    R[h].append(x.c[k] / x.o[j] - 1)
            o_ = trade(x, i, r[3], hzs[-1])
            if o_:
                outc[o_] += 1
    if n:
        b = {}
        lo_i, hi_i = min(days), max(days)
        for h in hzs:                         # any liquid Nifty 500 share over the same days, for comparison
            key = (h, lo_i, hi_i)
            if key not in base_ret:
                vals = []
                for x in SH.values():
                    for i in range(lo_i, hi_i + 1, 3):
                        if x.c[i] is None or not liquid(x, i):
                            continue
                        j, k = fwd(x, i, h)
                        if j is not None and x.o[j]:
                            vals.append(x.c[k] / x.o[j] - 1)
                base_ret[key] = statistics.mean(vals) if vals else None
            b[h] = base_ret[key]
        tot = sum(outc.values()) or 1
        BT[sid] = {"n": n, "from": DATES[lo_i], "to": DATES[hi_i],
                   "h": [{"d": h, "n": len(R[h]), "up": pct(sum(1 for v in R[h] if v > 0) / len(R[h])) if R[h] else None,
                          "avg": pct(statistics.mean(R[h])) if R[h] else None, "med": pct(statistics.median(R[h])) if R[h] else None,
                          "base": pct(b[h]) if b.get(h) is not None else None} for h in hzs],
                   "win": pct(outc["win"] / tot), "loss": pct(outc["loss"] / tot), "open": pct(outc["open"] / tot), "hz": hzs[-1]}
print("past results worked out in %.0fs" % (time.time() - t0))


# ---------------------------------------------------------------- today's matches -----
i = ND - 1
OUT = []
for sid, grp, name, fn, warm, hzs, rule in SCANNERS:
    hits = []
    for x in SH.values():
        if x.c[i] is None or not liquid(x, i):
            continue
        if PLEDGE.get(x.sym, 0) > 20:
            continue
        try:
            r = fn(x, i)
        except Exception as e:
            r = None
        if not r:
            continue
        strength, tags, entry, stop, note = r
        entry = round(max(entry, x.c[i]), 2)
        stop = round(stop, 2) if stop and stop < entry else round(entry * 0.92, 2)
        prevc = back(x.c, i, 1)
        hits.append({"s": x.sym, "ind": x.ind, "c": round(x.c[i], 2), "chg": round((x.c[i] / prevc - 1) * 100, 2) if prevc else None,
                     "score": score(x, i, strength), "tags": tags, "note": note, "entry": entry, "stop": stop,
                     "target": round(entry + 2 * (entry - stop), 2), "risk": round((entry - stop) / entry * 100, 1),
                     "liq": round((x.tv20[i] or 0) / 1e7, 1), "rs": RSR[x.sym][i], "dp": x.dp[i],
                     "nr": NEXTRES.get(x.sym, ""), "fno": x.sym in FO, "pledge": PLEDGE.get(x.sym)})
    hits.sort(key=lambda h: -h["score"])
    OUT.append({"id": sid, "group": grp, "name": name, "rule": rule, "count": len(hits), "hits": hits[:80],
                "bt": BT.get(sid), "notest": NOTEST.get(sid, "")})

above = [1 for x in SH.values() if x.c[i] is not None and x.s200[i] is not None and x.c[i] > x.s200[i]]
tot200 = [1 for x in SH.values() if x.c[i] is not None and x.s200[i] is not None]
p200 = round(100.0 * len(above) / len(tot200), 1) if tot200 else None
fund_have = sum(1 for s in N500 if FUND.get(s, {}).get("pe") is not None or FUND.get(s, {}).get("roe") is not None)
res = {"date": LAST, "updated": NOW.strftime("%Y-%m-%d %H:%M IST"), "universe": len(SH), "universe_name": "Nifty 500" if universe else "500 most traded",
       "liquid": sum(1 for x in SH.values() if x.c[i] is not None and liquid(x, i)),
       "mood": {"p200": p200, "label": "weak" if p200 is not None and p200 < 30 else "strong" if p200 is not None and p200 >= 60 else "mixed"},
       "fund": {"have": fund_have, "of": len(N500), "status": FUND_STATUS},
       "fund_at": max([v.get("at", "") for v in FUND.values()] or [""]), "history_days": ND, "scanners": OUT}
json.dump(res, open("scans/scans.json", "w"), separators=(",", ":"), ensure_ascii=False)
print("scanners saved:", ", ".join("%s %d" % (o["id"], o["count"]) for o in OUT))
try:
    st = json.load(open("status.json"))
    st.setdefault("parts", {})["scanners"] = "ok"; st["parts"]["fundamentals"] = FUND_STATUS
    json.dump(st, open("status.json", "w"), indent=1)
except Exception:
    pass
