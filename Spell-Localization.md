Never Island features a lightweight text parsing system which allows any spell’s description to be translated to any language with as few compromises as possible. It works by using special notation to check different variables which are defined by the spell at runtime, and then uses that information to decide what words to output.

# Examples
|Markup|Output|
|-|-|
|`Throw a fleck of flame, dealing {damage} damage.`|Throw a fleck of flame, dealing 5 damage.|
|`<badTag>Take {selfDamage} damage.</badTag> Protect selected entity from {shield} damage.`|**Take 1 damage.** Protect selected entity from 4 damage.|
|`You currently have {daggerCount} [daggerCount = 1? dagger\|daggers].`|You currently have 1 dagger.|
|`Actualmente tienes {daggerCount} [daggerCount = 1? daga\|dagas].`|Actualmente tienes 2 dagas.|

## TL;DR:
Localization will be pretty simple, don’t worry. An original English markup will be provided for each spell, so your job is just to replace all the non-variable words with whatever language you are translating to.
# Syntax Overview
|Symbol     |Meaning|
|----------|----|
|`{variableName}`|A variable to be inserted into the output. If the provided name does not exist, this produces an error.|
|`[variable conditional value? Output if true\|Output if false]`|A conditional which checks the value of a variable and outputs one of two things, based on the result.|
|`<tagName>Whatever text you want</tagName>`|A tag which marks a span of text to be visually enhanced by the spell.|
|`\n`|New line.|

# Variables
Variables are simple snippets that are contained within curly braces. At runtime, they are evaluated and re-evaluated whenever necessary, e.g. whenever the player upgrades the spell’s level (which would change the spell’s description.) This just means inserting a variable into the spell’s description:

|Variables|Markup|Output|
|-|-|-|
|level = 3|`This spell’s level is level.`|This spell’s level is level.|
|level = 3|`This spell’s level is {level}.`|This spell’s level is 3.|

Variables are manually defined by each spell’s source code, e.g. the {level} variable does not exist unless the spell requires it.

|Variables|Markup|Output|
|-|-|-|
|walletCount = 3|`Steal {walletCount} enemies’ wallets.`|Steal 3 enemies’ wallets.|
|explodeHats = 3, replaceHats = 2|`Explode {explodeHats} enemies’ hats, and replace {replaceHats} of them.`|Explode 3 enemies’ hats, and replace 2 of them.|

# Conditionals
Many languages have different word forms, depending on amount, possession, gender, etc. To accommodate this, it is possible to check variables and output different words depending on their value by using conditionals. These are contained within square brackets instead of curly ones, but their syntax is more complex:

`[variable conditional value? Output if true|Output if false]`

Here’s an example. This checks if the number of daggers is 1. If it is, it will output the singular “dagger”. If not, it will output the plural “daggers”.

`[daggerCount = 1? dagger|daggers]`

|Variables|Markup (They’re all identical)|Output|
|-|-|-|
|daggerCount = 0|`You currently have {daggerCount} [daggerCount = 1? dagger\|daggers].`|You currently have 0 daggers.|
|daggerCount = 1|`You currently have {daggerCount} [daggerCount = 1? dagger\|daggers].`|You currently have 1 dagger.|
|daggerCount = 2|`You currently have {daggerCount} [daggerCount = 1? dagger\|daggers].`|You currently have 2 daggers.|

## Conditional Symbols
There are several different conditional checks available. Here they are:

|Symbol|Meaning|
|-|-|
|=|Equal to|
|!=|Not equal to|
|>|Greater than|
|<|Less than|
|>=|Greater than or equal to|
|<=|Less than or equal to|

> == is also a valid symbol for “Equal to”.

## Advanced Logic

### In / out
Either or both values that conditionals check may be variables.
Additionally, it is valid for either output of a conditional to be empty.

### _And_ Operator
Conditionals can only ask a single question. If you want to ask more, you can nest conditionals simply by replacing their true/false outputs with another conditional.

`[damage >= 3? [damage <= 5? Both true|Only first true]|First false]`

### Whitespace
In conditional statements, whitespace is ignored until one space after the question mark.

`[daggerCount = 1? dagger|daggers]`

Is identical to 

`[daggerCount=1?dagger|daggers]`

Is NOT identical to 

`[daggerCount = 1?  dagger|daggers]`

The space preceding “dagger” will be included in the output, e.g. “ dagger”.

# Tags

To enhance the visuals of a spell, some may define certain spans of text which it wants to apply a special effect to, e.g. to make certain words wobble or shake.

`<tagName>Whatever text you want</tagName>`
