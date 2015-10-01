# Welcome to the CSGOWinBig wiki - created from RatexIndex!


## Get Pot Price in Title

All what you need to do is go to the script.js and edit **function update () {**
after **mostRecentGame = data['mostRecentGame'];** in a new line you put this in
**document.title = "$"+(parseInt(potPrice)/100).toFixed(2)+" Your Page Name";**

Example
```
    function update () {
        $.getJSON('php/update.php', function (jsonObj) {
            //console.log(JSON.stringify(jsonObj));
            handleJsonResponse(jsonObj, function (data) {
                var chat = data['chat'],
                    pot = data['pot'],
                    potPrice = data['potPrice'],
                    mostRecentGame = data['mostRecentGame'];
                document.title = "$"+(parseInt(potPrice)/100).toFixed(2)+" Your Page Name";
            });
        });
    }
```
## Edit Pot Size

All what you need to do is go to **php/deposit.php** and serch for **$maxPotCount = 60;**
you can see the pot size is 60 Items you need to make it small max 20 or 30 so edit **$maxPotCount = 20;**

After this you need to edit in the index.html this line
Items:<b> <span id="pot-items"></span> / **60**</b> | Total Pot Price: <b><span id="pot-price"></span></b>

Example
Items:<b> <span id="pot-items"></span> / **20**</b> | Total Pot Price: <b><span id="pot-price"></span></b>



More Information Coming Soon
Good Luck Have Fun