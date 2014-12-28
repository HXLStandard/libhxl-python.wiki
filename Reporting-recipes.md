These recipes are part of the [[HXL cookbook]]. Each recipe describes a general problem related to **data reporting,** then shows how to use the [HXL standard](http://hxlstandard.org) and the [[command-line tools]] to solve the problem.

## Recipes

* [R.1. Find value variants](#r1-find-value-variants)
* [R.2. Report on a donor's activities](#r2-report-on-a-donors-activities)

### R.1. Find value variants

**Problem:** data collected from multiple sources listing health-facility locations has inconsistent values in the #loctype (location type) column.

**Recipe:** use [[hxlcount (command)]] to find all the values used and determine which are the most popular, then use those to work with the data providers to develop standards:

```
hxlcount --tags loctype \
  <dataset-in.csv >dataset-out.csv
```

Running this command on an actual dataset of health facilities in Liberia produced the following result:

<table>
  <thead>
    <tr>
      <th>#loctype</th>
      <th>#x_count_num</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td></td>
      <td>131</td>
    </tr>
    <tr>
      <td>1 Gov. Hospital</td>
      <td>2</td>
    </tr>
    <tr>
      <td>1 Public Clinic</td>
      <td>38</td>
    </tr>
    <tr>
      <td>8 beds</td>
      <td>1</td>
    </tr>
    <tr>
      <td>Animal clinic</td>
      <td>1</td>
    </tr>
    <tr>
      <td>Cinic</td>
      <td>1</td>
    </tr>
    <tr>
      <td>Clinic</td>
      <td>500</td>
    </tr>
    <tr>
      <td>Clinic (?)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>Clinic (HC)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>Clinic?</td>
      <td>2</td>
    </tr>
    <tr>
      <td>Dentist? TBC</td>
      <td>1</td>
    </tr>
    <tr>
      <td>ETC</td>
      <td>2</td>
    </tr>
    <tr>
      <td>ETU</td>
      <td>1</td>
    </tr>
    <tr>
      <td>Ebola Treatment Center</td>
      <td>3</td>
    </tr>
    <tr>
      <td>GP? - TBC</td>
      <td>1</td>
    </tr>
    <tr>
      <td>GP? TBC</td>
      <td>6</td>
    </tr>
    <tr>
      <td>HC</td>
      <td>4</td>
    </tr>
    <tr>
      <td>Health Center</td>
      <td>45</td>
    </tr>
    <tr>
      <td>Hosp</td>
      <td>7</td>
    </tr>
    <tr>
      <td>Hospital</td>
      <td>39</td>
    </tr>
    <tr>
      <td>Triage</td>
      <td>2</td>
    </tr>
  </tbody>
</table>

### R.2. Report on a donor's activities

**Problem:** an OCHA regional office is asked to provide a monthly report of how many aid activities are funded by DFID in each country/administrative-level-one/cluster combination.

**Recipe:** use [[hxlfilter (command)]], [[hxlcount (command)]], and [[hxlrename (command)]] to filter and aggregate the regional 3W/4W data down to just a count of DFID activities in each #country/#adm1/#sector:

```
hxlfilter --filter funder=DFID <3w-data-in.csv | \
  hxlcount --tags country,adm1,sector | \
  hxlrename --rename x_count_num|activities_num \
  >dfid-report.csv
```

1. The _hxlfilter_ command removes all rows from the dataset where the column tagged #funder does not have the value "DFID".
2. The _hxlcount_ command counts the number of times each unique combination of values in the #country, #adm1, and #sector columns appears, discarding all other columns, then adds a new column tagged #x_count_num with the total count for each combination.
3. The _hxlrename_ command changes the generic hashtag #x_count_num to the more-descriptive #activities_num.

The resulting output (entirely made up for this recipe) might start like this:

<table>
  <thead>
    <tr>
      <th>#country</th>
      <th>#adm1</th>
      <th>#sector</th>
      <th>#activities_num</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Mali</td>
      <td>Bamako</td>
      <td>Education</td>
      <td>7</td>
    </tr>
    <tr>
      <td>Mali</td>
      <td>Bamako</td>
      <td>WASH</td>
      <td>12</td>
    </tr>
    <tr>
      <td>Mali</td>
      <td>Tombouctou</td>
      <td>Protection</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

### R.3. Study historical population movements

_TODO_

### R.4. Alert for values past a threshold

_TODO_

### R.5. Map activities for a specific cluster

_TODO_