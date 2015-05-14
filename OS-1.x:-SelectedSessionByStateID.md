OpenStates 1.x stores a session string for various states in `Library/Preferences/org.openstates.plist`. This looks like manually-selected session strings.


> Greg's comments: yep, if memory serves, this was an attempt to persist the last-browsed session for any given state that the user navigated to. That way, inter-app URL schema links would have a chance of working (like with watched bill notifications). Also the session setting would be restored when returning to that state. 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>ca</key>
    <string>20132014</string>
    <key>va</key>
    <string>2014specialI</string>
    <key>ak</key>
    <string>28</string>
    <key>tx</key>
    <string>833</string>
    <key>ct</key>
    <string>2014</string>
    <key>ms</key>
    <string>2012</string>
    <key>mn</key>
    <string>2013-2014</string>
    <key>ny</key>
    <string>2013-2014</string>
    <key>nc</key>
    <string>2011</string>
    <key>md</key>
    <string>2014</string>
</dict>
</plist>
```