The URI Exclusion Patterns feature (see **Rapid Cache → Plugin Options → URI Exclusion Patterns**) can be used to exclude specific pages on your site from being cached, including the Home Page.

Using the powerful [Watered-Down Regex Syntax](https://github.com/megaoptim/rapid-cache/wiki/Watered-Down-Regex-Syntax), it is possible to define an exclusion pattern that will match the beginning of a URI _and_ the end of a URI. In the URI Exclusion Patterns panel (see **Dashboard → Rapid Cache → Plugin Options → URI Exclusion Patterns**), we'll enter a pattern that will tell Rapid Cache to exclude the home page from being cached. 

To exclude only the home page, enter the following as a URI Exclusion:

```
^/$
```


**Explanation of pattern**: 

- `^` = beginning of the string
- `/` = a literal slash character
- `$` = end of the string

This pattern says to match any URI that starts and ends with a slash, which means that it's the home page.

![URI Exclusion Patterns: Exclude Home Page](https://raw.githubusercontent.com/megaoptim/rapid-cache-kb/master/images/questions/20-1.png)


The Watered-down Regular Expression syntax is supported in several existing Rapid Cache features and makes it possible to fine-tune the Rapid Cache configuration to suit your needs. For more information on the Watered-Down Regular Expression Syntax, see [this Article](https://github.com/megaoptim/rapid-cache/wiki/Watered-Down-Regex-Syntax).