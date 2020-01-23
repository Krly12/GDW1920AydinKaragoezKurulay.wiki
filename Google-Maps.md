// style the background color of the tree view
 .tree-view {
   // background-color: whitesmoke;
 }

 // style the background and foreground colors on the atom-text-editor-element itself
 atom-text-editor {
   // color: white;
   // background-color: hsl(180, 24%, 12%);
 }

 // style UI elements inside atom-text-editor
 atom-text-editor .cursor {
   // border-color: red;
 }



 /readline modul
 const readline = require('readline');
 const rl = readline.createInterface({
     input: process.stdin,
     output: process.stdout
 });

 //Auf Konsole eigenen Namen augeben
 console.log("Lorin Kilic");

 var request = require("request");
 //var user_id = "1190984423";
 var user_id = "oyis";
 var essensplan_id;
 var token = "Bearer BQBhoOMji0S99VAsUMCK7LQ7dHYHzcqENkeaHBsz_XvmRV9e8-8U_ol5w4_kVcps7xgh6i5Fi8KqJi8UqQzG8o8d57CvtSLRm2tM3poB8dMGkCU8bvsSyQKL00A8wIOkKntSYvjEZaGLsafe7WXa";
 var essesnplan_url = "https://maps.googleapis.com/maps/api/" + user_id + "/essensplan_id";
 var essensplan_id_url;
 var lebensmittel_url;

 request({
     url: essensplan_url,
     headers: {
         "Authorization": token
     }
 }, function(err, res) {
     if (res) {
         var essensplan = JSON.parse(res.body);
         essensplan_url = "https://maps.googleapis.com/maps/api/" + essensplan.items[0].id;
         console.log(essensplan.items[0].name);
         console.log(essensplan_url);
         request({
             url: essensplan_url,
             headers: {
                 "Authorization": token
             }
         }, function(err, res) {
             if (res) {
                 var essensplan = JSON.parse(res.body);
                 essensplan.tracks.items.forEach(element => {
                     console.log(element.track.name + "  " + element.track.essensplan.release_date);
                     album_url = "https://maps.googleapis.com/maps/api/" + element.track.essensplan.id;
                     request({
                         url: lebensmittel_url,
                         headers: {
                             "Authorization": token
                         }
                     }, function(err, res) {
                         if (res) {
                             var essensplan = JSON.parse(res.body);
                             console.log(essensplan.lebensmittel);
                         }
                     })
                 })

             }
         })
     }
 })

 //Verfügbarkeit prüfen
 if (navigator.geolocation) {

 }

 //Abfragen der Position
 var button =document.getElementById('los');
 button.addEventListener ('click', ermittlePosition);
 var ausgabe = document.getElementById('ausgabe');

 function ermittlePosition() {
   if (navigator.geolocation) {
       navigator.geolocation.getCurrentPosition(zeigePosition);
   } else {
       ausgabe.innerHTML = 'Ihr Browser unterstützt keine Geolocation.';
   }
 }

 function zeigePosition(position) {
   ausgabe.innerHTML = "Ihre Koordinaten sind:<br> Breite: " + position.coords.latitude +
   "<br>Länge: " + position.coords.longitude;

   //Rückgabe von Fehlermeldungen
   navigator.geolocation.getCurrentPosition(zeigePosition, zeigeFehler); //Für Positionsabfrage
   navigator.geolocation.watchPosition(zeigePosition, zeigeFehler);  //Für Verfolgung

   function zeigeFehler(error) {
       switch(error.code) {
           case error.PERMISSION_DENIED:
               x.innerHTML = "Benutzer lehnte Standortabfrage ab."
               break;
           case error.POSITION_UNAVAILABLE:
               x.innerHTML = "Standortdaten sind nicht verfügbar."
               break;
           case error.TIMEOUT:
               x.innerHTML = "Die Standortabfrage dauerte zu lange (Time-out)."
               break;
           case error.UNKNOWN_ERROR:
               x.innerHTML = "unbekannter Fehler."
               break;
       }
   }

 //Verfolge jede Standortveränderung
   var id, ziel, options;
 //Verfolgen beginnen
 id = navigator.geolocation.watchCurrentPosition(verfolgePosition);

 function verfolgePosition(pos) {
   var aktuell = pos.coords;

   if (ziel.latitude === aktuell.latitude && ziel.longitude === aktuell.longitude) {
     console.log('Sie haben Ihr Ziel erreicht');
     //Verfolgen beenden
     navigator.geolocation.clearWatch(id);
   }
 }

 ziel = {
   latitude : 0,
   longitude: 0
 };

 options = {
   enableHighAccuracy: false,
   timeout: 5000,
   maximumAge: 0
 };

 //Standortabfrage ausprobieren
 var button =document.getElementById('los');
 button.addEventListener ('click', ermittlePosition);
 var ausgabe = document.getElementById('ausgabe');

 function ermittlePosition() {
   if (navigator.geolocation) {
       navigator.geolocation.getCurrentPosition(zeigePosition);
   } else {
       ausgabe.innerHTML = 'Ihr Browser unterstützt keine Geolocation.';
   }
 }

 function zeigePosition(position) {
   ausgabe.innerHTML = "Ihre Koordinaten sind:<br> Breite: " + position.coords.latitude +
   "<br>Länge: " + position.coords.longitude;
 }



 //Rückgabe von Fehlermeldungen
 navigator.geolocation.getCurrentPosition(zeigePosition, zeigeFehler); //Für Positionsabfrage
 navigator.geolocation.watchPosition(zeigePosition, zeigeFehler);  //Für Verfolgung

 function zeigeFehler(error) {
     switch(error.code) {
         case error.PERMISSION_DENIED:
             x.innerHTML = "Benutzer lehnte Standortabfrage ab."
             break;
         case error.POSITION_UNAVAILABLE:
             x.innerHTML = "Standortdaten sind nicht verfügbar."
             break;
         case error.TIMEOUT:
             x.innerHTML = "Die Standortabfrage dauerte zu lange (Time-out)."
             break;
         case error.UNKNOWN_ERROR:
             x.innerHTML = "unbekannter Fehler."
             break;
     }
 }

 //verfolge jede Standortänderung
 var id, ziel, options;
 //Verfolgen beginnen
 id = navigator.geolocation.watchCurrentPosition(verfolgePosition);

 function verfolgePosition(pos) {
   var aktuell = pos.coords;

   if (ziel.latitude === aktuell.latitude && ziel.longitude === aktuell.longitude) {
     console.log('Sie haben Ihr Ziel erreicht');
     //Verfolgen beenden
     navigator.geolocation.clearWatch(id);
   }
 }

 ziel = {
   latitude : 0,
   longitude: 0
 };

 options = {
   enableHighAccuracy: false,
   timeout: 5000,
   maximumAge: 0
 };

 //GPS-Ortung
 navigator.geolocation.getCurrentPosition(zeigePosition, zeigeFehler, {
    enableHighAccuracy: true,
    timeout: 5000,
    maximumAge: 60000
 });
 navigator.geolocation.watchPosition(zeigePosition, zeigeFehler, {
    enableHighAccuracy:true
 });

 //Standortabfrage ausprobieren
 var button =document.getElementById('los');
 button.addEventListener ('click', ermittlePosition);
 var ausgabe = document.getElementById('ausgabe');

 function ermittlePosition() {
   if (navigator.geolocation) {
       navigator.geolocation.getCurrentPosition(zeigePosition, zeigeFehler);
   } else {
       ausgabe.innerHTML = 'Ihr Browser unterstützt keine Geolocation.';
   }
 }


 function zeigePosition(position) {
   var latlon = position.coords.latitude + "," + position.coords.longitude;
   var img_url = "http://maps.googleapis.com/maps/api/staticmap?center="
   +latlon+"&zoom=14&size=600x400&sensor=false";
   document.getElementById('ausgabe').innerHTML = "<img src='"+img_url+"'>";
 }


 //Open Street Maps
 <script src="https://cdnjs.cloudflare.com/ajax/libs/openlayers/2.13.1/OpenLayers.js"></script>
 </head>
 <body>
 <h1>HTML5 - Geolocation<br>aktuellen Standort in einer OpenStreetmap-Karte ausgeben</h1>
 <main>
   <p>Sobald Sie auf den Button klicken, werden Ihre Koordinaten ermittelt und in einem Kartenausschnitt ausgegeben.</p>
   <button id="los">Los!</button>
   <div id="karte"></div>
 </main>
 function zeigePosition(position) {
   map = new OpenLayers.Map('karte');
   map.addLayer(new OpenLayers.Layer.OSM());

   var lonLat = new OpenLayers.LonLat( position.coords.longitude ,position.coords.latitude )  //Mitte der Karte angeben
         .transform(
           new OpenLayers.Projection('EPSG:4326'),  // transform from WGS 1984
           map.getProjectionObject()  // to Spherical Mercator Projection
         );

   var zoom= 12;

   var markers = new OpenLayers.Layer.Markers( 'Markers' );  //Marker einfügen
   map.addLayer(markers);

   markers.addMarker(new OpenLayers.Marker(lonLat));

   map.setCenter (lonLat, zoom);
 }