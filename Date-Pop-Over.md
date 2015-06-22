Welcome to the khadev.uijs wiki!
# Date Pop Over
It is simple carlendar web component which develop by JQuery and bootstrap.

I've developed this component because I found problem of many component can't show on Bootstrap Modal Editor , so diffult edit css and not support Thai Buddish Year then I just created it and will add more features in the future.

It support simple locale such as th-TH (Thai Buddish Year) , en-US. By the way everyone can get my source code to add locale which not included for this version yet.

It support simple format such as 
dd/MM/yyyy (th-TH), MM/dd/yyyy (en-US) 

## Dependencies
 * JQuery version 1.11.3 +
 * Bootstrap version 3.3.4 +

## How to Setup
**Download Code from**
https://github.com/apaichon/khadev.uijs

Add HTML Tag
    
    ``<link data-require="bootstrap-css@*" data-semver="3.3.1" rel="stylesheet" href="//maxcdn.bootstrapcdn.com/bootstrap/3.3.1/css/bootstrap.min.css" />
     
    ``<script data-require="jquery@*" data-semver="2.1.4" src="http://code.jquery.com/jquery-2.1.4.min.js"></script>
     
    ``<script data-require="bootstrap@*" data-semver="3.3.2" src="//maxcdn.bootstrapcdn.com/bootstrap/3.3.2/js/bootstrap.min.js"></script>

    ``<script src="../datePopOver.min.js"> </script>

##Create datePopOver
* HTML
    ``<input type='text' id='dtStartDate' class="form-control"/>
    ``<input type='text' id='dtEndDate' class="form-control"/>
* JavaScript
    ``var startDate =  $("#dtStartDate").datePopOver({locale:"th-TH"});
    ``$("#dtEndDate").datePopOver({locale:"en-US"});

##Get Date Object
    ``startDate.getDate()

##Optional
 ``var startDate =  $("#dtStartDate").datePopOver({optionals});
* locale --> th-TH , en-US
* totalWeek --> number week to show date
* defaultDate --> time stamp to set show date (new Date().getTime())

##Online Example
http://embed.plnkr.co/aRcyeHJovhebFAUmVnD9/



  