The command `iamge` does not even enable itself unless it is properly configured. This command has a rather simple configuration, but it must be done correctly. An example with dummy data below:

```json
{
	"images"	:	{
		"exampleTerm1"	:	[
			"exampleURL1",
			"exampleURL2",
			"exampleURL3"
		],
		"exampleTerm2"	:	[
			"exampleURL4",
			"exampleURL5",
			"exampleURL6"
		],
		"exampleTerm3"	:	[
			"exampleURL7",
			"exampleURL8",
			"exampleURL9"
		]
	}
}
```

The term dictates what term must be used to get call on a particular image set. In the following array include all desired image URLs.