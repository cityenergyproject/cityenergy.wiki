### Once a dataset has been uploaded to CartoDB, is it possible to replace it?

Yes. The best way to do this is to upload the dataset to CartoDB under a different name. Once you made any necessary adjustments to the dataset, such as conversion to numeric types, and made sure that the column names haven't changed, delete the old dataset from the data dashboard and rename the new table to match the old name.

### Where's my configuration file?

Within your City Energy Project codebase (found under [github.com/cityenergyproject](https://github.com/cityenergyproject)), look in `src/cities`. Chicago, for example, is [`src/cities/chicago.json`](https://github.com/cityenergyproject/chicago/blob/master/src/cities/chicago.json).

### How can I change the fields showed in the building popup?

Within `<city>.json`, there's a section called `popup_fields` ([for Chicago, e.g.](https://github.com/cityenergyproject/chicago/blob/master/src/cities/chicago.json#L17-L27)). Within this, `field` refers to the column name in CartoDB and `label` to the description you wish to apply to it. Fields are displayed according to their order within `popup_fields`.

### How can I add/remove category filters on the top bar?

Within an individual layer definition in the `map_layers` ([in `chicago.json`](https://github.com/cityenergyproject/chicago/blob/master/src/cities/chicago.json#L29-L35)), change `display_type` to `category`. (Note: Category filters will only display the top 10 values in a given category.)

For example:

```json
{
  "title": "Neighborhood",
  "field_name": "neighborhood",
  "display_type": "category",
  "section": "Property Information",
  "description": "The Community Area where the property is located. There are 77 Community Areas defined by the City of Chicago."
}
```

### How can I add/remove filters in the sidebar?

Within an individual layer definition in the `map_layers` ([in `chicago.json`](https://github.com/cityenergyproject/chicago/blob/master/src/cities/chicago.json#L43-L52)), change `display_type` to `range`. (Note: Range filters also require `color_range` and `range_slice_count` to be configured.) These filters only make sense with numeric values.

For example:

```json
{
  "title": "GHG Intensity",
  "field_name": "ghg_intensity_kg_co2e_ft2",
  "display_type": "range",
  "range_slice_count": 18,
  "color_range": ["#6BB0A5","#DAC04D","#F77156"],
  "unit": "Metric Tons CO₂e/ft²",
  "section": "Greenhouse Gas Emissions",
  "description": "Total Greenhouse Gas Emissions divided by property's gross floor area, measured in kilograms of carbon dioxide equivalent per square foot."
}
```

### How can I track the number of visitors to my site?

The data visualization platform does not provide such a thing out of the box, although adding trackers for Google Analytics and the like is fairly straightforward. To do so, send us a tracking code from your service of choice and we'll wire it up into the application.

### Is hosting really free?

Yup.

GitHub Pages is a free service for all GitHub users. Since all of the City Energy Project code is public, GitHub itself is free (they only charge for private projects). And because we fall within the data limits and make the data public, each city fits within CartoDB's free plan (map and data views are free anyway).