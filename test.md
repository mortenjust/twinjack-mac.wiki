```xml
        <activity>
            <intent-filter>
                <action name="com.grocerybuddy.supermarket-list">
                <context-relevancy>
                	<location is-near-location-categories="supermarket, convenience store" radius="30m">
                	<timeinterval>7am-11pm</timeinterval>
                	<notification enabled="true">
                	<auto-fire enabled="false">
            </intent-filter>
            <meta-data />
        </activity>

        <activity>
            <intent-filter>
                <action name="com.runkeeper.start-tracking">
                <context-relevancy>
                	<activity is="running" min-confidence-pct="70">
                	<timeinterval>7am-11pm</timeinterval>
                	<notification enabled="true">
                	<auto-fire enabled="false">
            </intent-filter>
            <meta-data />
        </activity>


        <activity>
            <intent-filter>
                <action name="com.spotify.start-playlist">
                <context-relevancy>
                	<activity includes="running" min-confidence-pct="80">
                	<device class="headphones" plugged-in="true">
                	<notification enabled="true">
                	<auto-fire enabled="false">
            </intent-filter>
            <meta-data />
        </activity>
```

