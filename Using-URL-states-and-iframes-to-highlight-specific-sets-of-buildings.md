A key feature of the map is that every state of the interface is saved in the URL. That includes the map zoom and location, but also the state of all the numeric and category filters and whether a specific building is selected.

So you can highlight, say, the [top 10 buildings based on Energy Star score](http://cityenergyproject.github.io/cityenergy/#los_angeles/2014?layer=energy_star_score&metrics[]=energy_star_score&sort=energy_star_score&order=desc&lat=34.093041824023125&lng=-118.30215454101562&zoom=11&building=3991363), with the top building highlighted on the map. Or maybe you want to show [buildings in a single council district ranked by source energy use](http://cityenergyproject.github.io/cityenergy/#los_angeles/2014?categories[0][field]=councildistrict2012&categories[0][values][]=1&categories[0][other]=false&layer=weather_normalized_source_eui_kbtu_ft&metrics[]=energy_star_score&metrics[]=weather_normalized_source_eui_kbtu_ft&sort=weather_normalized_source_eui_kbtu_ft&order=desc&lat=34.07882486401269&lng=-118.23709487915039&zoom=12).

The default map state tells one general story (usually just Energy Star score), but with saved links, you can highlight many different slices of your data.

You can copy the state of the map and link to it from any standard HTML editor, like the one in a content Management System.

To make this feature more useful, the map includes an "iFrame" view that allows you to embed different map states into other pages. That way, a page for a council district or a specific building type (like [police and fire stations](http://cityenergyproject.github.io/cityenergy/#los_angeles/2014?categories[0][field]=primary_property_type_self_selected&categories[0][values][]=Fire+Station&categories[0][values][]=Police+Station&categories[0][other]=false&layer=weather_normalized_source_eui_kbtu_ft&metrics[]=weather_normalized_source_eui_kbtu_ft&sort=weather_normalized_source_eui_kbtu_ft&order=desc&lat=34.093041824023125&lng=-118.3018112182617&zoom=11) could include a map highlighting just the relevant buildings.

To make iFrame links, append `iframe.html` to the root URL of your map, like this, [http://cityenergyproject.github.io/cityenergy/iframe.html](http://cityenergyproject.github.io/cityenergy/iframe.html), and then set the map parameters like you want them.

Copy the resulting URL and put it into an iFrame block like this:

```html
   <iframe src="http://cityenergyproject.github.io/iframe.html/cityenergy/#los_angeles/2014?categories[0][field]=primary_property_type_self_selected&categories[0][values][]=Fire+Station&categories[0][values][]=Police+Station&categories[0][other]=false&layer=weather_normalized_source_eui_kbtu_ft&metrics[]=weather_normalized_source_eui_kbtu_ft&sort=weather_normalized_source_eui_kbtu_ft&order=desc&lat=34.093041824023125&lng=-118.3018112182617&zoom=11" 
width="100%" height="600px" />
```

The height and width settings for the iFrame might vary based on parent website conditions. Assuming you are placing the iFrames within a larger content management system, you may also need to secure special permission from the website managers to use iframes. 