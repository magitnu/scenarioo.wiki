Details are a generic data structure used for adding metadata in various places.

Each details field is actually a String -> Any map. For adding some simple information, you could e.g. just use it like a String -> String map:

    <details>
        <entry>
            <key>key1</key>
            <value xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="xs:string">value1</value>
        </entry>
        <entry>
            <key>key2</key>
            <value xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="xs:string">value2</value>
        </entry>
    </details>

There's one special trick: If an object in the details data structure has the two fields `type` and `name` it automatically becomes part of the Scenarioo object repository. You could e.g. add the following details to all steps that store user settings:

        <details>
            <entry>
                <key>Service Calls</key>
                <value xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="objectList">
                    <items xsi:type="objectDescription">
                        <name>storeUserSettings</name>
                        <type>serviceCall</type>
                        <details>
                            <entry>
                                <key>time needed</key>
                                <value xsi:type="xs:int">379</value>
                            </entry>
                        </details>
                    </items>
                    <items xsi:type="objectDescription">
                        <name>loadNotifications</name>
                        <type>serviceCall</type>
                        <details>
                            <entry>
                                <key>time needed</key>
                                <value xsi:type="xs:int">210</value>
                            </entry>
                        </details>
                    </items>
                </value>
            </entry>
        </details>

