## Gitify Config for extraction: 

```
    mxcalendars_calendars:
        class: mxCalendarCalendars
        package: mxcalendars
        primary:
            - id
            - name
    mxcalendars_categories:
        class: mxCalendarCategories
        primary:
            - id
            - name
    mxcalendars_feeds:
        class: mxCalendarFeed
        primary:
            - id
    mxcalendars_settings:
        class: mxCalendarSettings
        primary:
            - id
            - name
    mxcalendars_wug:
        class: mxCalendarEventWUG
        primary:
            - id
            - eventid
    mxcalendars_events:
        class: mxCalendarEvents
        primary:
            - id
            - title
    mxcalendars_events_images:
        class: mxCalendarEventImages
        primary:
            - id
            - event_id
    mxcalendars_events_videos:
        class: mxCalendarEventVideos
        primary:
            - id
            - event_id
``` 