# observium-cmdline-95th-percentile
Generate 95th Percentile values from your customer interfaces in Observium for the previous month, or for the current month so far.

- Reference your observium config.php file, to automatically connect to the DB and discover your interfaces marked with "Cust:" in the description
- Send an email summary or display to the console
- Generate values for the previous month, or for the current month so far

#### Requirements

Python 3 with PyMySQL, NumPy and the rrdtool bindings.  On Debian/Ubuntu:

```
apt install python3-pymysql python3-numpy python3-rrdtool
```

#### Observium RRD retention (important)

95th percentile billing is worked out from 5-minute samples.  Observium's stock RRD layout only keeps 5-minute samples for **7 days**; after that they are consolidated into 30-minute averages.  When this script asks for a whole month, rrdtool hands back those 30-minute averages, and a customer who bursts for a minute or two every hour is billed for a fraction of what a 5-minute 95th would show (we saw 38 Mbps instead of 203 Mbps on one port).

Keep at least a month of 5-minute samples.  In Observium's `config.php`, set the RRA layout to the stock default with the first archive grown from 2016 rows (7 days) to 10080 rows (35 days):

```php
$config['rrd']['rra'] = "RRA:AVERAGE:0.5:1:10080 RRA:AVERAGE:0.5:6:2976 RRA:AVERAGE:0.5:24:1440 RRA:AVERAGE:0.5:288:1440 " .
                        "RRA:MIN:0.5:6:1440 RRA:MIN:0.5:96:360 RRA:MIN:0.5:288:1440 " .
                        "RRA:MAX:0.5:6:1440 RRA:MAX:0.5:96:360 RRA:MAX:0.5:288:1440";
```

This only affects RRDs Observium creates from then on, and it applies to every RRD, not just customer ports (port RRDs grow by roughly 55%).  Observium's own `$config['rrd']['rra_300']['accurate']` preset (93 days of 5-minute data) also works, but makes RRDs about five times larger.

Existing customer port RRDs need growing once with `rrdtool resize`.  Run it between polls, as root, from an empty directory (it writes `resize.rrd` to the current directory), and keep a copy of each file:

```
cd "$(mktemp -d)"
f=/opt/observium/rrd/<device>/port-<ifIndex>.rrd
cp -p "$f" "$f.bak"
rows=$(rrdtool info "$f" | sed -n 's/^rra\[0\]\.rows = //p')
rrdtool resize "$f" 0 GROW $((26784 - rows))    # 26784 rows = 93 days of 5-minute samples
mv resize.rrd "$f"
```

History that has already been consolidated cannot be recovered, so the first fully accurate month is the first whole month after the change.

#### Warnings in the report

A customer line gets a warning when the numbers can't be trusted:

- `only 30-minute averages cover this period`: the RRD doesn't keep 5-minute samples for the whole period (see above).
- `samples cover only N% of this period`: there are gaps, for example a newly grown RRD, a poller outage or a new port.

#### Configuration

At the top of bill95.py you'll find SMTP configuration variables.  Here you can specify the from address as well as the SMTP server to use.

#### Variables

Below are the command line arguments you can supply

```

--observium-config  Path to your observium configuration file
--email <emailaddress>  Specifying this will send an email, and not print anything to the terminal
--prev  This will generate 95th percentile values for the previous month
--rrd-base  Specify the base path of your rrd files.  It defaults to /opt/observium/rrd if nothing is supplied

```

#### Automate it?

Run this in cron.  I'm running it on the 1st of the month, to generate values for the previous month
