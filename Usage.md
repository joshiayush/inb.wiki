# Usage

Before reading the usage guide make sure you have completed the [Commence][_commence] guide.

## Basic

This section shows how you can use [__inb__][_inb] at a very basic level.

### `send`

To send invitations on [LinkedIn][_linkedin] to random people 😂 use `send` command.

```shell
python3 inb/inb.py send --email ayush854032@gmail.com --password not-gonna-show-anyone
```

<br/>

<div align="center">

<img src="https://github.com/joshiayush/inb/raw/master/media/inb.gif" height="500" />

</div>

<br/>

The way the above command work is it takes in your `username` i.e., value for the `--email` flag and your `password` i.e., value for the `--password` flag and sends invitation to `20` random people on [LinkedIn][_linkedin] and by random people I mean people on your `MyNetwork` page.

__Note: This command will only send invitation to `20` people on [LinkedIn][_linkedin]__ and that is because the default limit for the command `send` is internally set to `20`.

__Overriding default limit:__

```shell
python3 inb/inb.py send --email ayush854032@gmail.com --password not-gonna-show-anyone --limit 40
```

You can override the default limit by passing a `--limit` option over the command line, you can maximize the limit upto `80` not above that.

To know more about what else you can do with this command type,

```shell
python3 inb/inb.py send --help
```

<p align="right"><a href="#attention-aliens">Attention Aliens!</a></p>

### `search`

To send invitations on [LinkedIn][_linkedin] and this time not to random people but to people who belong to a specific industry 😎 use `search` command.

```shell
python3 inb/inb.py search --email "ayush854032@gmail.com" --password "not-gonna-show-anyone" --keyword "Software Developer"
```

The way the above command work is it takes in your `username` i.e., value for the `--email` flag and your `password` i.e., value for the `--password` flag and sends invitation to `40` people on [LinkedIn][_linkedin] who belong the given industry i.e., value given to the `--keyword` flag.

__Note: This command will only send invitation to `40` people on [LinkedIn][_linkedin]__ and that is because the default limit for the command `send` is internally set to `40`, although, you can also give a limit explicitly but that's a future topic.

<p align="right"><a href="#attention-aliens">Attention Aliens!</a></p>

### Attention Aliens!

When using [__inb__][_inb] if you encounter `NoSuchElementException` or something similar then that means that [LinkedIn][_linkedin] has updated its `DOM` elements and you want the developer of project [__inb__][_inb] to update the elements used inside the program, so if it happens to you then please file an issue on [__inb__][_inb]'s [issue tracker][_inb_issue_tracker].

Also, there's more to [__inb__][_inb] then we've covered yet. I'm gonna add more information in future so please be patient.

<!-- Definitions -->

[_inb]: https://github.com/joshiayush/inb
[_linkedin]: https://www.linkedin.com/
[_commence]: https://github.com/joshiayush/inb/wiki/Commence
[_inb_issue_tracker]: https://github.com/joshiayush/inb/issues