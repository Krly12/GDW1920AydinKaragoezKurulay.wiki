 * Your Stylesheet
  *
  * This stylesheet is loaded when Atom starts up and is reloaded automatically
  * when it is changed and saved.
  *
  * Add your own CSS or Less to fully customize Atom.
  * If you are unfamiliar with Less, you can read more about it here:
  * http://lesscss.org
  */


 /*
  * Examples
  * (To see them, uncomment and save)
  */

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
 }