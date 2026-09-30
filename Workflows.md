# Surface Spec: CLI
The set of subcommand, flag, option, and positional argument declarations for AWeber workflows.

## `aweber`
```
COMMAND:
  workflows  Manage automation workflows
```

## `aweber workflows`
```
COMMAND:
  add-step     Add a step to a workflow
  create       Create a workflow
  delete       Delete a workflow and return its messages to Drafts
  list         List the workflows on a list
  publish      Publish a workflow's working copy
  show         Show a workflow, its steps and its exit tags
  update       Update a workflow's name, status and properties
  update-step  Change, move or delete a workflow step
```

## `aweber workflows add-step`
```
COMMAND:
  message  Add a message step
  wait     Add a wait step
  tag      Add a tag step
  feed     Add a feed step
  split    Add a split step

--list <LIST>                      The workflow's list (required when WORKFLOW is a name)
--before <STEP-ID>                 Place the new step just before that step
--after <STEP-ID>                  Place the new step just after that step
--branch <SPLIT-STEP-ID> <yes|no>  Append to that branch of that split
--inside <STEP-ID>                 Place the step inside that feed step's loop

WORKFLOW  Workflow name or id
```

## `aweber workflows add-step message`
```
--when-opened-apply-tag <TAG>    On open, apply this tag
--when-opened-remove-tag <TAG>   On open, remove this tag
--when-opened-exit               On open, exit the workflow
--no-open-automation             Remove the open automation
--when-clicked-apply-tag <TAG>   On click, apply this tag
--when-clicked-remove-tag <TAG>  On click, remove this tag
--when-clicked-exit              On click, exit the workflow
--link <URL>                     Limit the click rule to these links (repeatable) [default: every link]
--remove-click-rule <N>          Delete click rule n

MESSAGE-ID  The message this step sends
```

## `aweber workflows add-step wait`
```
--for <DURATION>                Wait this long, e.g. 45m, 4h, 2d, 1w, 6mo
--send-on <DAYS>                The days a subscriber may move on: comma-separated sun, mon, tue, wed, thu, fri, sat, or weekdays, or every-day
--send-at <HH:MM>               The time of day on those days: 24-hour, minutes 00 or 30
--subscriber-timezone <yes|no>  Resolve this step's time in the subscriber's own timezone instead of the workflow's
```

## `aweber workflows add-step tag`
```
--apply <TAG>   Apply this tag (repeatable)
--remove <TAG>  Remove this tag (repeatable)
```

## `aweber workflows add-step feed`
```
--url <RSS-URL>           The feed's url
--check-every <INTERVAL>  How often to check the feed
--check-times <N>         Stop checking after this many checks; steps may then follow the feed

MESSAGE-ID  The message this step sends
```

## `aweber workflows add-step split`
```
--when-tagged <TAG>     The tag the subscriber is tested for
--when-opened           Test whether any message the workflow sent was opened
--when-clicked          Test whether any message the workflow sent was clicked
--link <URL>            Limit the click test to this link [default: every link]
--link-contains <TEXT>  Limit the click test to links containing this text
```

## `aweber workflows create`
```
--list <list>                        The list name or unique list ID
--from <from>                        Duplicate this workflow, sharing code or name instead of starting empty
--timezone <timezone>                The workflow timezone, e.g. America/New_York
--sharing <sharing>                  Let anyone holding the sharing code copy this workflow (yes|no)
--starter <starter>                  What starts a subscriber (new-subscriber|tag)
--starter-tag <starter-tag>          The tag that starts a subscriber
--add-exit-tag <add-exit-tag>        Remove the subscriber if they get this tag
--remove-exit-tag <remove-exit-tag>  Stop this tag from removing a subscriber

name  The workflow name
```

## `aweber workflows delete`
```
--list <list>  The list name or unique list ID

workflow  The workflow id, or its name with --list
```

## `aweber workflows list`
```
--list <list>                The list name or unique list ID
--status <status>            Only workflows with this status
--starter-tag <starter-tag>  Only workflows started by this tag
```

## `aweber workflows publish`
```
--list <list>  The list name or unique list ID
--discard      Throw away the unpublished changes instead of publishing

workflow  The workflow id, or its name with --list
```

## `aweber workflows show`
```
--list <list>  The list name or unique list ID
--published    Show the published version instead of the working copy
--draft        Show only the unpublished changes
--no-stats     Omit the stats fields

workflow  The workflow id, or its name with --list
```

## `aweber workflows update`
```
--list <list>                        The list name or unique list ID
--name <name>                        Rename the workflow
--status <status>                    Set the running status (active|paused|draining|stopped)
--timezone <timezone>                The workflow timezone, e.g. America/New_York
--sharing <sharing>                  Let anyone holding the sharing code copy this workflow (yes|no)
--starter <starter>                  What starts a subscriber (new-subscriber|tag)
--starter-tag <starter-tag>          The tag that starts a subscriber
--add-exit-tag <add-exit-tag>        Remove the subscriber if they get this tag
--remove-exit-tag <remove-exit-tag>  Stop this tag from removing a subscriber

workflow  The workflow id, or its name with --list
```

## `aweber workflows update-step`
```
--list <list>                                        The list name or unique list ID
--message <message>                                  Swap the step's message
--for <for>                                          Wait this long, e.g. 45m, 4h, 2d, 1w, 6mo
--send-on <send-on>                                  The days a subscriber may move on
--send-at <send-at>                                  The time of day on those days
--subscriber-timezone <subscriber-timezone>          Resolve this step's time in the subscriber's own timezone (yes|no)
--apply <apply>                                      A tag the step applies
--remove [<remove>]                                  A tag the step removes, or, with no value, delete the step
--url <url>                                          The RSS feed url
--check-every <check-every>                          How often the feed is checked: 1h, 1d, 1w, 1mo
--check-times <N>                                    Stop checking after this many checks; steps may then follow the feed
--link-contains <TEXT>                               Limit the click test to links containing this text
--when-tagged <TAG>                                  The tag the split tests the subscriber for
--when-opened                                        Test whether any message the workflow sent was opened
--when-clicked                                       Test whether any message the workflow sent was clicked
--when-opened-apply-tag <when-opened-apply-tag>      On open, apply this tag
--when-opened-remove-tag <when-opened-remove-tag>    On open, remove this tag
--when-opened-exit                                   On open, exit the workflow
--no-open-automation                                 Remove the open automation
--when-clicked-apply-tag <when-clicked-apply-tag>    On click, apply this tag
--when-clicked-remove-tag <when-clicked-remove-tag>  On click, remove this tag
--when-clicked-exit                                  On click, exit the workflow
--link <link>                                        Limit the click rule to these links
--remove-click-rule <remove-click-rule>              Delete click rule n
--before <before>                                    Place the step just before that step
--after <after>                                      Place the step just after that step
--branch <SPLIT> <BRANCH>                            Place the step in that branch of that split
--inside <STEP-ID>                                   Place the step inside that feed step's loop

workflow  The workflow id, or its name with --list
step-id   The step's id, as `show` reports it
```