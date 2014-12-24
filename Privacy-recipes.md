These recipes are part of the [[HXL cookbook]]. Each recipe describes a general problem related to **data privacy,** then shows how to use the [[HXL standard|http://hxlstandard.org]] and the [[command-line tools]] to solve the problem.

Normally, you will put these recipes in a [[script or batchfile|HXL cookbook#22-using-shell-scripts-batch-files]] to automate or semi-automate data cleanup.

## Recipes

### P.1. Remove personally-identifiable information

**Goal:** automatically remove the names, email addresses, and phone numbers from an internal 3W (activity information) dataset every time it is released to the public.

The first solution is to use the [[hxlcut (command)]] to remove any columns with the #name, #email, or #phone HXL hashtags:

```
hxlcut -C name,email,phone 3W-in.csv 3W-out.csv
```

This is called a _blacklist_ approach: the command will remove those three hashtags, but will leave any others in the original dataset. There is, however, the risk that you might add new hashtags with personally-identifiable information (PII) in the future, and that the script won't remove those.  

An alternative is the _whitelist_ approach of listing only the hashtags you want included, and removing everything else by default:

```
hxlcut -c org,sector,subsector,country,adm1,period_date
```

This command whitelists the hashtags #org (who), #sector and #subsector (what), #country and #adm1 (where), and #period_date (when), and deletes all other columns in your source dataset.

### P.2. Aggregate data for anonymity

_TODO_

### P.3. Automated privacy monitoring and alerts

_TODO_

### P.4. Restrict e-mail address domains

_TODO_
