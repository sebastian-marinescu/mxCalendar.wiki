Calendar-Chunk in resource:
```
<div class="calendar-wrapper">
    [[!mxcalendar?
        &debug=`0`
        &addJQ=`1`
        &ajaxResourceId=`42`
        &modalView=`1`
        &displayType=`calendar`
        &dateformat=`%d.%m.%Y`
        &timeformat=`%H:%M`
        &dateseperator=`.`
        
        &tplDetailModal=`Calendar-Detail`
        &tplEvent=`Calendar-Event`
        &tplMonth=`Calendar-Month`
        &tplCategoryWrap=`Nothing`
        &tplCategoryItem=`Nothing`
        
        &gmapAPIKey=`[[++google_api_key]]`
        &gmapRegion=`[[++cultureKey]]`
    ]]
</div>
```

AJAX-Resource (Calendar-API): 
```
[[!mxcalendar?
    &debug=`0`
    &addJQ=`0`
    &modalView=`1`
    &ajaxResourceId=`439`
    &tplDetail=`Calendar-Detail`
    &tplDetailModal=`Calendar-Detail`
    &dateformat=`%d.%m.%Y`
    &timeformat=`%H:%M`
    &dateseperator=`.`
    &contextFilter=`[[*context_key]]`
    &gmapAPIKey=`[[++google_api_key]]`
]]
```