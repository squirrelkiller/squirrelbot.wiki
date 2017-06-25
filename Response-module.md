The response module is a rather complex feature, and it is strongly recommended you only configure it if you understand how it works.

```json
{
	"responder"		:	{
		"serversToRunIn"	:	["Server ID numbers to run this feature in go here"],
		"channelsToRunIn"	:	["Specific channel ID numbers to run this feature in go here"],
		"adminUsers"		:	["User ID numbers for admin users goes in here"],
		"noLimits"		:	["Channels where the rate limiting timer does not apply go here"],
		"ignore"		:	["Channels to completely ignore go here"],
		"timer"			:	3600000,
		"responses"		:	[
			{
				"regex"		:	["regexs terms go here as strings"],
				"reactions"	:	["Strings to image URLs go here"],
				"last"		:	{}
			}
		]
	}
}
```

Note that the `timer` value is the minimum time between automated response messages in milliseconds.