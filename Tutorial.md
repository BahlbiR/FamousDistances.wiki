# Welcome to Our Tutorial
## Overview
For this app, we will be creating a way for users to be able to view some of the most iconic landmarks in the world on a map with their pictures overlaid on top and a line connecting them. 
<br><br>![](https://i.imgur.com/eKhfDsD.png) ![](https://i.imgur.com/zHMUhCb.png)

                       
## Getting Started
The first thing you’ll need to get started is a computer with Android Studio installed. 

## First Step - Creating a New Project
This app is going to be relying on the Google Maps API. Luckily, Android Studio has a very easy process for creating an app with Google Maps. When you’re creating a new project, make sure that you select the Google Maps Activity. It should look like this:
<br><br>![](https://i.imgur.com/dINRG2B.png)<br><br>
Android Studio will create a MapsActivity file, from here, go to your AndroidManifest.xml file and follow the instructions on the website that is linked to get your API key.  When your project gets created, Android Studio will also create a new layout file for you called activity_maps.xml and a new class called MapsActivity.kt We will use these files later on in the project.

## Second Step - Creating the Main Screen
The second step in creating the app is creating the main page. This will be the very first page that gets loaded when our users open up the app. In order to do this you need to create a new layout file, we’re calling it activity_main then drag two text views to the top of the screen. These will hold the names of the app and a short description that instructs the user how to use the app. The first text view should say “Famous Distances” and the second should say “Select two landmarks from the lists below to find the distance between the two. To see your selections on a map, click the button below.” After that, drag two more text labels on the screen that are labeled “From:” and “To:”. These text views will label our spinners that hold the list of landmarks available to users. Speaking of spinners, drag two on the screen under the From and To labels we just created. Now drag one more text view onto the screen, place it just under the second spinner. The default landmarks will be Christ the Redeemer and the Eiffel Tower. That means the text view should display “Christ the Redeemer and Eiffel Tower are ? Miles apart. Don’t worry about the question mark for now, later we will add in functionality that allows the user to see the distances between landmarks with the tap of a button. Lastly, drag two buttons onto the screen below everything else, the two should be right next to each other. The one on the left should be labeled Calculate Distance and the other should read See on a Map. When you’re done, the final screen should look like this:
<br><br>![](https://i.imgur.com/qCsWQVi.png)

## Third Step - Creating an ArrayList for our landmarks
To make things easier, we’ll use an array list to hold all of our landmarks. Each entry in the array will be what we call a LandmarkItem, this will encompass the name of the landmark and its latitude and longitude. Start off by creating a new file called LandmarkContent.kt and create a new object called LandmarkContent. You can do that by following this code:

 `import java.util.ArrayList`

 `object LandmarkContent {`

    `val ITEMS: MutableList<LandmarkItem> = ArrayList()`

    `fun addItem(item: LandmarkItem) {`
        `ITEMS.add(item)`
    `}`

    `//create the object's parameters`
    `data class LandmarkItem(`
        `val name: String, val latitude: Double, val longitude: Double`
    `)`
 `}`

## Fourth Step - Creating the Landmarks Array
Before we move on, we need to create a string array in the string.xml file in the values folder. You can accomplish this with the following code.

`<string-array name="landmarks">`
   `<item>Christ The Redeemer</item>`
   `<item>Eiffel Tower</item>`
   `<item>Golden Gate Bridge</item>`
   `<item>Great Wall of China</item>`
   `<item>Pyramids of Giza</item>`
   `<item>Statue of Liberty</item>`
   `<item>Sydney Opera House</item>`
`</string-array>`

## Fifth Step - Creating the Class for the Main Activity
To start off, we’ll want to create a set of variables that we will use to specify some defaults for our landmark values and some integer values we’ll rely on later. The following code will accomplish this: 

`private var fromSelection : String? = "Christ the Redeemer"`
`private var toSelection : String? = "Eiffel Tower"`
`private var fromLandmark : String? = fromSelection`
`private var toLandmark : String? = toSelection`
`private var fromIndex = 0`
`private var toIndex = 1`

In the onCreate function, make sure your setContentView() is pointing to the correct layout file we created earlier. 

The next step is to populate the array holding the landmarks and their coordinates.

`val christ : LandmarkContent.LandmarkItem = LandmarkContent.LandmarkItem("Christ the Redeemer", -22.9519, -43.2105)`
`val eiffel : LandmarkContent.LandmarkItem = LandmarkContent.LandmarkItem("Eiffel Tower", 48.8584, 2.2945)`
`val gate : LandmarkContent.LandmarkItem = LandmarkContent.LandmarkItem("Golden Gate Bridge", 37.8199, -122.4783)`
`val wall : LandmarkContent.LandmarkItem = LandmarkContent.LandmarkItem("Great Wall of China", 40.4319, 116.5704)`
`val pyramids : LandmarkContent.LandmarkItem = LandmarkContent.LandmarkItem("Pyramids of Giza", 29.9792, 31.1342)`
`val statue : LandmarkContent.LandmarkItem = LandmarkContent.LandmarkItem("Statue of Liberty", 40.6892, -74.0445)`
`val opera : LandmarkContent.LandmarkItem = LandmarkContent.LandmarkItem("Sydney Opera House", -33.8568, 151.2153)`

`addItem(christ)`
`addItem(eiffel)`
`addItem(gate)`
`addItem(wall)`
`addItem(pyramids)`
`addItem(statue)`
`addItem(opera)`


Now we need to create variables that allow us to manipulate our widgets with code. 

`val mapButton = findViewById<Button>(R.id.mapButton)`
`val distanceButton = findViewById<Button>(R.id.distanceButton)`
`val distanceText = findViewById<TextView>(R.id.distanceLabel)`
`val fromSpinner = findViewById<Spinner>(R.id.fromSpinner)`
`val toSpinner = findViewById<Spinner>(R.id.toSpinner)`

The next step is to initialize our spinners and adapters so that we can populate them with our landmarks.

`val adapter = ArrayAdapter.createFromResource(`
   `this, R.array.landmarks,`
   `androidx.appcompat.R.layout.support_simple_spinner_dropdown_item`
`)`
`adapter.setDropDownViewResource(androidx.appcompat.R.layout.support_simple_spinner_dropdown_item)`
`fromSpinner.adapter = adapter`
`toSpinner.adapter = adapter`

`val fromPos = adapter.getPosition(fromSelection)`
`fromSpinner.setSelection(fromPos)`

`val toPos = adapter.getPosition(toSelection)`
`toSpinner.setSelection(toPos)`

`fromSpinner.onItemSelectedListener = object : AdapterView.OnItemSelectedListener {`
   `override fun onItemSelected(adapterView: AdapterView<*>, view: View?, i: Int, l: Long) {`
       `fromSelection = adapterView.getItemAtPosition(i) as String`
       `fromLandmark = fromSelection`

       `if (fromLandmark == "Christ The Redeemer"){`
           `fromIndex = 0`
       `}`
       `else if (fromLandmark == "Eiffel Tower"){`
           `fromIndex = 1`
       `}`
       `else if (fromLandmark == "Golden Gate Bridge"){`
           `fromIndex = 2`
       `}`
       `else if (fromLandmark == "Great Wall of China"){`
           `fromIndex = 3`
       `}`
       `else if (fromLandmark == "Pyramids of Giza"){`
           `fromIndex = 4`
       `}`
       `else if (fromLandmark == "Statue of Liberty"){`
           `fromIndex = 5`
       `}`
       `else if (fromLandmark == "Sydney Opera House"){`
           `fromIndex = 6`
       `}`
   `}`

   `override fun onNothingSelected(adapterView: AdapterView<*>?) {}`
`}`

`toSpinner.onItemSelectedListener = object : AdapterView.OnItemSelectedListener {`
   `override fun onItemSelected(adapterView: AdapterView<*>, view: View?, i: Int, l: Long) {`
       `toSelection = adapterView.getItemAtPosition(i) as String`
       `toLandmark = toSelection`

       `if (toLandmark == "Christ The Redeemer"){`
           `toIndex = 0`
       `}`
       `else if (toLandmark == "Eiffel Tower"){`
           `toIndex = 1`
       `}`
       `else if (toLandmark == "Golden Gate Bridge"){`
           `toIndex = 2`
       `}`
       `else if (toLandmark == "Great Wall of China"){`
           `toIndex = 3`
       `}`
       `else if (toLandmark == "Pyramids of Giza"){`
           `toIndex = 4`
       `}`
       `else if (toLandmark == "Statue of Liberty"){`
           `toIndex = 5`
       `}`
       `else if (toLandmark == "Sydney Opera House"){`
           `toIndex = 6`
       `}`
   `}`
   `override fun onNothingSelected(adapterView: AdapterView<*>?) {}`
`}`

Now that our spinners are initialized, we’re going to create a function that allows the user to calculate the distance between their selected landmarks using only the coordinates. We do this by using what’s known as the haversine formula. More information about it can be found here: [https://en.wikipedia.org/wiki/Haversine_formula](https://en.wikipedia.org/wiki/Haversine_formula)

`fun haversine_distance(fromLat: Double, fromLong: Double, toLat: Double, toLong: Double) : Double{`
   `var R = 3958.8; // Radius of the Earth in miles`
   `var rlat1 = fromLat * (Math.PI/180); // Convert degrees to radians`
   `var rlat2 = toLat * (Math.PI/180); // Convert degrees to radians`
   `var difflat = rlat2-rlat1;  //Radian difference (latitudes)`
   `var difflon = (toLong-fromLong) * (Math.PI/180); // Radian difference (longitudes)`

   `var d = 2 * R * Math.asin(Math.sqrt(Math.sin(difflat/2)*Math.sin(difflat/2)+Math.cos(rlat1)*Math.cos(rlat2)*Math.sin(difflon/2)*Math.sin(difflon/2)));`
   `return d;`


To be clear,  we placed this function inside the onCreate function.

Now that we can calculate distance, it’s time to finish our Calculate Distance button. Set up a listener on the button and change the distance text like so:

`distanceButton.setOnClickListener {`
   `distanceText.text = "${fromLandmark} and ${toLandmark} are about ${haversine_distance(LandmarkContent.ITEMS[fromIndex].latitude, LandmarkContent.ITEMS[fromIndex].longitude,`
       `LandmarkContent.ITEMS[toIndex].latitude, LandmarkContent.ITEMS[toIndex].longitude).roundToInt()} Miles apart"`
`}`

Ok, the last step is to finish off our See on Map button by setting up a listener on it and then using an intent to transfer the landmarks that were chosen on the spinners to our MapsActivity.kt file.

`var individualLocationLauncher  = registerForActivityResult(ActivityResultContracts.StartActivityForResult()) { result ->`
   `if (result.resultCode == Activity.RESULT_OK) {`
       `val data: Intent? = result.data`
   `}`
`}`

`mapButton.setOnClickListener{`
   `val intent = Intent(this@MainActivity, MapsActivity::class.java)`

   `intent.putExtra("fromLandmark", LandmarkContent.ITEMS[fromIndex].name)`
   `intent.putExtra("fromLatitude", LandmarkContent.ITEMS[fromIndex].latitude)`
   `intent.putExtra("fromLongitude", LandmarkContent.ITEMS[fromIndex].longitude)`

   `intent.putExtra("toLandmark", LandmarkContent.ITEMS[toIndex].name)`
   `intent.putExtra("toLatitude", LandmarkContent.ITEMS[toIndex].latitude)`
   `intent.putExtra("toLongitude", LandmarkContent.ITEMS[toIndex].longitude)`

   `individualLocationLauncher.launch(intent)`
`}`

Again, make sure this is in the onCreate function. Now that we’ve sent our information off, we can begin to get it displayed on our map.

## Sixth Step - Creating the Maps Screen
Remember that activity_maps file that was created for us when we started the project? That’s the layout that is actually going to display the map to the user. Luckily for us, we won’t have to drag any new widgets onto the screen.

Head to your MapsActivtiy.kt file that was also created when we started the project. You should see a good amount of code that comes already written. This code initializes the map for you, binds the class to the activity, and places a marker for you down in Sydney. We will delete this marker as it is not necessary. 

Start off by creating 6 new private variables in the class, like so:

`private var fromLatitude = 0.0`
`private var fromLongitude = 0.0`
`private var toLatitude = 0.0`
`private var toLongitude = 0.0`
`private var fromLandmark : String? = "Christ the Redeemer"`
`private var toLandmark : String? = "Eiffel Tower"`

These variables will be used to hold the information we sent from the MainActivty.kt file made earlier and help us set markers on the appropriate location.

Next, in the onMapReady function, we want to grab the variables we sent over on the intent and place them in our new variables. To do this, we’ll have to check to see if our intent has the variable we’re looking for, and if it does, assign them to their appropriate variables. We can do that with the following code:

`if (intent.hasExtra("fromLatitude")) {`
   `fromLatitude = intent.getDoubleExtra("fromLatitude", 0.0)`
`}`
`if (intent.hasExtra("fromLongitude")) {`
   `fromLongitude = intent.getDoubleExtra("fromLongitude", 0.0)`
`}`
`if (intent.hasExtra("fromLandmark")) {`
   `fromLandmark = intent.getStringExtra("fromLandmark")`
`}`
`if (intent.hasExtra("toLatitude")) {`
   `toLatitude = intent.getDoubleExtra("toLatitude", 0.0)`
`}`
`if (intent.hasExtra("toLongitude")) {`
   `toLongitude = intent.getDoubleExtra("toLongitude", 0.0)`
`}`
`if (intent.hasExtra("toLandmark")) {`
   `toLandmark = intent.getStringExtra("toLandmark")`
`}`


After that, create a new variable and assign it to the LatLng function using the fromLatitude and fromLongitude as arguments. This will allow us to place a marker at the location in google maps.
But before we do anything else, we’ll need to grab some images of the landmarks we are going to make available in the app so that we can overlay them on the map. We found seven images we like from google images. Drag those images into the drawable folder and name and id them appropriately.

Now that we have our images, we’ll have to initialize them for later use. We can do this using a GroundOverlayOptions function, this allows us to anchor the image to a certain location, in this case, it’s the fromLocation variable we made earlier. We’ll also have to specify the size we want our images to be, we’ve settled on 900000. This can all be accomplished with code like this:

`val christ1 = GroundOverlayOptions()`
   `.image(BitmapDescriptorFactory.fromResource(R.drawable.christ))`
   `.position(fromLocation, 900000f, 900000f)`
`val eiffel1 = GroundOverlayOptions()`
   `.image(BitmapDescriptorFactory.fromResource(R.drawable.eiffel))`
   `.position(fromLocation, 900000f, 900000f)`
`val ggb1 = GroundOverlayOptions()`
   `.image(BitmapDescriptorFactory.fromResource(R.drawable.ggb))`
   `.position(fromLocation, 900000f, 900000f)`
`val giza1 = GroundOverlayOptions()`
   `.image(BitmapDescriptorFactory.fromResource(R.drawable.giza))`
   `.position(fromLocation, 900000f, 900000f)`
`val gwoc1 = GroundOverlayOptions()`
   `.image(BitmapDescriptorFactory.fromResource(R.drawable.gwoc))`
   `.position(fromLocation, 900000f, 900000f)`
`val liberty1 = GroundOverlayOptions()`
   `.image(BitmapDescriptorFactory.fromResource(R.drawable.liberty))`
   `.position(fromLocation, 900000f, 900000f)`
`val soh1 = GroundOverlayOptions()`
   `.image(BitmapDescriptorFactory.fromResource(R.drawable.soh))`
   `.position(fromLocation, 900000f, 900000f)`

The arguments in the fromResource method will of course have to be filled in using the image IDs you came up with when you found your landmark images.

Now we move onto the most important step of this tutorial, actually placing our markers, adding the images on the map, changing the color of the marker to give our app some variety, and giving a title to our markers that name the landmarks they are placed on.

To do this, we’re going to use a when statement on our fromLandmark variable. That way, the appropriate information will be displayed depending on the user’s input. Anything we want to display on the map is going to have to be done using the mMap variable that was created when the file was. First we’ll show the code that does this and then explain.

`when (fromLandmark) {`
   `"Christ the Redeemer" ->{`
       `mMap.addMarker(MarkerOptions().position(fromLocation).title("${fromLandmark} Marker")`
           `.icon(BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_RED)))`
       `mMap.addGroundOverlay(christ1)`
   `}`
   `"Eiffel Tower" -> {`
       `mMap.addMarker(MarkerOptions().position(fromLocation).title("${fromLandmark} Marker")`
           `.icon(BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_ORANGE)))`
       `mMap.addGroundOverlay(eiffel1)`
   `}`
   `"Golden Gate Bridge" -> {`
       `mMap.addMarker(MarkerOptions().position(fromLocation).title("${fromLandmark} Marker")`
           `.icon(BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_YELLOW)))`
       `mMap.addGroundOverlay(ggb1)`
   `}`
   `"Pyramids of Giza" -> {`
       `mMap.addMarker(MarkerOptions().position(fromLocation).title("${fromLandmark} Marker")`
           `.icon(BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_GREEN)))`
       `mMap.addGroundOverlay(giza1)`
   `}`
   `"Great Wall of China" -> {`
       `mMap.addMarker(MarkerOptions().position(fromLocation).title("${fromLandmark} Marker")`
           `.icon(BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_BLUE)))`
       `mMap.addGroundOverlay(gwoc1)`
   `}`
   `"Statue of Liberty" -> {`
       `mMap.addMarker(MarkerOptions().position(fromLocation).title("${fromLandmark} Marker")`
           `.icon(BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_ROSE)))`
       `mMap.addGroundOverlay(liberty1)`
   `}`
   `"Sydney Opera House" -> {`
       `mMap.addMarker(MarkerOptions().position(fromLocation).title("${fromLandmark} Marker")`
           `.icon(BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_VIOLET)))`
       `mMap.addGroundOverlay(soh1)`
   `}`
`}`


So for each landmark we want to add a marker using the addMarker function and then edit its appearance using MarkerOptions. This way we can specify that we want the marker at the appropriate coordinate and title it correctly. Then we use the .icon method to change the hue of the marker. Lastly, we use addGroundOverlay to place the image of the landmark right on top of the marker.

Now that we’ve got one landmark handled, we have to repeat the same thing for the second one. The exact same steps are required, the only difference is that we use the toLatitude, toLongitude, and the toLandmark variables. 

`val toLocation = LatLng(toLatitude, toLongitude)`

`// variables for adding images to map`
`val christ2 = GroundOverlayOptions()`
   `.image(BitmapDescriptorFactory.fromResource(R.drawable.christ))`
   `.position(toLocation, 900000f, 900000f)`
`val eiffel2 = GroundOverlayOptions()`
   `.image(BitmapDescriptorFactory.fromResource(R.drawable.eiffel))`
   `.position(toLocation, 900000f, 900000f)`
`val ggb2 = GroundOverlayOptions()`
   `.image(BitmapDescriptorFactory.fromResource(R.drawable.ggb))`
   `.position(toLocation, 900000f, 900000f)`
`val giza2 = GroundOverlayOptions()`
   `.image(BitmapDescriptorFactory.fromResource(R.drawable.giza))`
   `.position(toLocation, 900000f, 900000f)`
`val gwoc2 = GroundOverlayOptions()`
   `.image(BitmapDescriptorFactory.fromResource(R.drawable.gwoc))`
   `.position(toLocation, 900000f, 900000f)`
`val liberty2 = GroundOverlayOptions()`
   `.image(BitmapDescriptorFactory.fromResource(R.drawable.liberty))`
   `.position(toLocation, 900000f, 900000f)`
`val soh2 = GroundOverlayOptions()`
   `.image(BitmapDescriptorFactory.fromResource(R.drawable.soh))`
   `.position(toLocation, 900000f, 900000f)`

`// Add images of to landmark to map and change hue`
`when (toLandmark) {`
   `"Christ the Redeemer" -> {`
       `mMap.addMarker(MarkerOptions().position(toLocation).title("${toLandmark} Marker")`
           `.icon(BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_RED)))`
       `mMap.addGroundOverlay(christ2)`
   `}`
   `"Eiffel Tower" -> {`
       `mMap.addMarker(MarkerOptions().position(toLocation).title("${toLandmark} Marker")`
           `.icon(BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_ORANGE)))`
       `mMap.addGroundOverlay(eiffel2)`
   `}`
   `"Golden Gate Bridge" -> {`
       `mMap.addMarker(MarkerOptions().position(toLocation).title("${toLandmark} Marker")`
           `.icon(BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_YELLOW)))`
       `mMap.addGroundOverlay(ggb2)`
   `}`
   `"Pyramids of Giza" -> {`
       `mMap.addMarker(MarkerOptions().position(toLocation).title("${toLandmark} Marker")`
           `.icon(BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_GREEN)))`
       `mMap.addGroundOverlay(giza2)`
   `}`
   `"Great Wall of China" -> {`
       `mMap.addMarker(MarkerOptions().position(toLocation).title("${toLandmark} Marker")`
           `.icon(BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_BLUE)))`
       `mMap.addGroundOverlay(gwoc2)`
   `}`
   `"Statue of Liberty" -> {`
       `mMap.addMarker(MarkerOptions().position(toLocation).title("${toLandmark} Marker")`
           `.icon(BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_ROSE)))`
       `mMap.addGroundOverlay(liberty2)`
   `}`
   `"Sydney Opera House" -> {`
       `mMap.addMarker(MarkerOptions().position(toLocation).title("${toLandmark} Marker")`
           `.icon(BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_VIOLET)))`
       `mMap.addGroundOverlay(soh2)`
   `}`
`}`


Ok, we’re almost done here. The last thing we want to add to the map is a line that connects the two landmarks on the map. Google allows you to do this by using what they call a polyline. You add the coordinates of where you want your line to reach and it places it down for you. That can be accomplished with the following code:

`val polylineOptions = PolylineOptions()`
   `.add(LatLng(fromLatitude, fromLongitude))`
   `.add(LatLng(toLatitude, toLongitude))`
`val polyline = mMap.addPolyline(polylineOptions)`


That’s it! You’ve now created our app. Before this tutorial officially ends, we want to add in some code that places a back button in our app. This will allow users to keep putting in different landmarks. To do that, override the function onBackPressed function as such:

`override fun onBackPressed() {`
   `super.onBackPressed()`
   `finish()`
`}`

### Voila! Happy coding!

## Further Reading
Essentially, the most important part of creating this app is reading documentation and knowing a few things about the Android SDK like spinners, intents, and data structures. If one wanted to, instead of using intents you could use the Nav Graph to navigate between screens. We went with intents because we felt it was easier.

One way this app could be improved is by allowing people to enter in their own coordinates and finding the distance between them as well as placing markers on the area they entered on a google map. Additionally, you could use the location SDK to allow people to enter in an address and then convert it to a coordinate that could be used to place a marker. This would be easier due to the fact that people care about addresses and not coordinates.

Link to GitHub repo: [https://github.com/BahlbiR/FamousDistances](https://github.com/BahlbiR/FamousDistances)<br>
Maps SDK documentation: [https://developers.google.com/maps/documentation/android-sdk/overview?section=tasks](https://developers.google.com/maps/documentation/android-sdk/overview?section=tasks)<br>
YouTube video from research: [https://www.youtube.com/watch?v=7TIAT5zlrmc](https://www.youtube.com/watch?v=7TIAT5zlrmc)<br>
Distance between two points tutorial: [https://cloud.google.com/blog/products/maps-platform/how-calculate-distances-map-maps-javascript-api](https://cloud.google.com/blog/products/maps-platform/how-calculate-distances-map-maps-javascript-api)<br>
Google Docs Version of our Tutorial: [https://docs.google.com/document/d/1xhtvuD_C68Kw_yQjUx2oOcGJKziTdVPYUoxo21Zn8Tg/edit?usp=sharing](https://docs.google.com/document/d/1xhtvuD_C68Kw_yQjUx2oOcGJKziTdVPYUoxo21Zn8Tg/edit?usp=sharing)


