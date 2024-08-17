imagiNix | Studios

First and foremost, THANK YOU VERY MUCH! Thank you for purchasing iN Commercial Fishing, we truly do appreciate your support!

# Dependencies
- ox_lib
- qb-core

## OPTIONAL:
> The script is designed to work with any boat model you choose but we recommend the following model:
The ORIGINAL post can be found at the following link, BUT we recommend downloading OUR version from our TEBEX store:
https://www.gtainside.com/en/gta5/boats/176213-reefer-add-on-fivem-lod-s-extras/

# INSTALLATION
## STEP 1: Database Installation
> Run the 'commercial_fishing.sql' file in your database so that the neccessary table can be created.

## STEP 2: Item Installation
> Navigate to the directory and add these items  ->   qb-core\shared\items.lua   
#### STYLE 1
```
com_fishing_license = { name = 'com_fishing_license', label = 'Commercial Fishing License', weight = 0, type = 'item', image = 'com_fishing_license.png', unique = true, useable = false, shouldClose = false, description = 'Permit to indicate that you may fish large amounts' },
com_boating_license = { name = 'com_boating_license', label = 'Commercial Boating License', weight = 0, type = 'item', image = 'com_boating_license.png', unique = true, useable = false, shouldClose = false, description = 'Permit to indicate that you may pilot a commercial fishing boat' },
rentalpapers = { name = 'rentalpapers', label = 'Rental Papers', weight = 0, type = 'item', image = 'rentalpapers.png', unique = true, useable = false, shouldClose = false, description = 'This document proves that the specified vehicle is rented.' },
```

#### STYLE 2
```
com_fishing_license = {
    name = 'com_fishing_license',
    label = 'Commercial Fishing License',
    weight = 0,
    type = 'item',
    image = 'com_fishing_license.png',
    unique = true,
    useable = false,
    shouldClose = false,
    description = 'Permit to indicate that you may fish large amounts'
},
com_boating_license = {
    name = 'com_boating_license',
    label = 'Commercial Boating License',
    weight = 0,
    type = 'item',
    image = 'com_boating_license.png',
    unique = true,
    useable = false,
    shouldClose = false,
    description = 'Permit to indicate that you may pilot a commercial fishing boat'
},
rentalpapers = { 
    name = 'rentalpapers',
    label = 'Rental Papers',
    weight = 0,
    type = 'item',
    image = 'rentalpapers.png',
    unique = true,
    useable = false,
    shouldClose = false, 
    description = 'This document proves that the specified vehicle is rented.'
},
```

### [qb-inventory]
> Navigate to this directory and add  ->   qb-inventory\server\commands.lua 
```
elseif itemData['name'] == 'com_fishing_license' then
    info.firstname = player.PlayerData.charinfo.firstname
    info.lastname = player.PlayerData.charinfo.lastname
    info.birthdate = player.PlayerData.charinfo.birthdate
    info.type = 'Commercial Fishing License'
elseif itemData['name'] == 'com_boating_license' then
    info.firstname = player.PlayerData.charinfo.firstname
    info.lastname = player.PlayerData.charinfo.lastname
    info.birthdate = player.PlayerData.charinfo.birthdate
    info.type = 'Commercial Boating License'  
elseif itemData['name'] == 'com_boating_license' then
    info.firstname = player.PlayerData.charinfo.firstname
    info.lastname = player.PlayerData.charinfo.lastname
    info.vehiclename = ''
    info.plate = '' 
```

### [qs-inventory]
> IF USING qs-inventory navigate to this directory and add  ->   qs-inventory\config\metadata.js
```
} else if (itemData.name == "com_fishing_license") {
    $(".item-info-title").html("<p>" + `${itemData.info.label|| label}` + "</p>");
    $(".item-info-description").html(
        "</span></p><p><strong>First Name: </strong><span>" +
        itemData.info.firstname +
        "</span></p><p><strong>Last Name: </strong><span>" +
        itemData.info.lastname +
        "</span></p><p><strong>Birth Date: </strong><span>" +
        itemData.info.birthdate  +
        "</span></p><p><strong>Licenses: </strong><span>" +
        itemData.info.type +
        "</span></p>"
    ); 
} else if (itemData.name == "com_boating_license") {
    $(".item-info-title").html("<p>" + `${itemData.info.label|| label}` + "</p>");
    $(".item-info-description").html(
        "</span></p><p><strong>First Name: </strong><span>" +
        itemData.info.firstname +
        "</span></p><p><strong>Last Name: </strong><span>" +
        itemData.info.lastname +
        "</span></p><p><strong>Birth Date: </strong><span>" +
        itemData.info.birthdate +
        "</span></p><p><strong>Licenses: </strong><span>" +
        itemData.info.type +
        "</span></p>"
    );
} else if (itemData.name == "rentalpapers") {
    $(".item-info-title").html("<p>" + `${itemData.info.label|| label}` + "</p>");
    $(".item-info-description").html(
    "</span></p><p><strong>First Name: </strong><span>" +
        itemData.info.firstname +
        "</span></p><p><strong>Last Name: </strong><span>" +
        itemData.info.lastname +
        "</span></p><p><strong>Plate: </strong><span>" +
        itemData.info.plate +
        "</span></p><p><strong>Vehicle Model: </strong><span>" +
        itemData.info.vehiclename +
        "</span></p>"
    );
```

## STEP 3: Inventory Images
> In your inventory's 'Image' folder add the images from 'iN_cf\install\images'

## STEP 4: License Settings
### 4.1
> Navigate to this directory ->   qb-cityhall\config.lua
> Find 'Config.AvailableJobs' and JUST ABOVE '['trucker'] = { ['label'] = 'Trucker', ['isManaged'] = false },' add the following:
```
['com_fishing'] = { ['label'] = 'Commercial Fishing', ['isManaged'] = false }, 
```

Find '['weaponlicense'] = { label = 'Weapon License', cost = 50, metadata = 'weapon' },' and JUST BELOW it add the following:
```
['com_fishing_license'] = {
    label = 'Commercial Fishing License',
    cost = 5,
    metadata = 'com_fishing'
},
['com_boating_license'] = {
    label = 'Commercial Boating License',
    cost = 5,
    metadata = 'com_boating'
},
```

### 4.2
> Navigate to this directory ->   qb-cityhall\server\main.lua
>Find "elseif item == 'weaponlicense' then" and add the following JUST BELOW it and before the 'else':
```
elseif item == 'com_fishing_license' then
    info.firstname = Player.PlayerData.charinfo.firstname
    info.lastname = Player.PlayerData.charinfo.lastname
    info.birthdate = Player.PlayerData.charinfo.birthdate
elseif item == 'com_boating_license' then
    info.firstname = Player.PlayerData.charinfo.firstname
    info.lastname = Player.PlayerData.charinfo.lastname
    info.birthdate = Player.PlayerData.charinfo.birthdate
```

### 4.3
> Navgate to this directory ->   qb-core\shared\jobs.lua
> Find 'unemployed = { label = 'Civilian', defaultDuty = true, offDutyPay = false, grades = { ['0'] = { name = 'Freelancer', payment = 10 } } },' then JUST BELOW it add the following:
```
com_fishing = { label = 'Fisherman', defaultDuty = true, offDutyPay = false, grades = { ['0'] = { name = 'Fisherman', payment = 0 } } },
```

### 4.4
> Navgate to this directory ->   qb-core\config.lua
Find 'weapon = false,' and JUST BELOW add the following:
```
com_fishing = false,
com_boating = false 
```

## STEP 5: sv_customise Settings
> Be sure to set your 'Give' and 'Remove' events for your license item in 'sv_customise.lua'

## STEP 6: cl_customise Settings
> Be sure to set your 'Vehicle Keys' event and 'Notify' events in 'cl_customise.lua'

## Step 7: config_customise Settings
> BACKUP YOUR config_customise.lua BEFORE YOU EDIT IT.
> Go to 'iN_cf\config\config_customise.lua' and alter the settings to suit your server needs.

## STEP 10: server.cfg
> Add the following in your 'server.cfg'
```
ensure iN_cf
```

> __NOTE: Be sure to start the script AFTER its dependencies!__

## STEP 9: ENJOY!!
> Please enjoy this Commercial Fishing script and may it bring joy to your server!