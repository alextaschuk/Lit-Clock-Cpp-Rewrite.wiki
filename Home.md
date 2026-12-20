# What does the wiki cover?

The purpose of the wiki is to cover all documentation pertaining to adding and editing quotes.


# Quote Criteria

This section outlines the criteria to follow when adding a new quote or evaluating if an existing quote should be modified (or removed). Every quote for the clock should conform to these criteria (for the most part; some of the criteria are subjective and/or loosly enforced).

- _Note_: [Rainbow CSV](https://marketplace.visualstudio.com/items?itemName=mechatroner.rainbow-csv) is a useful VS Code extension that makes it easier to identify which column a piece of text belongs to, and to quickly check if the CSV file is consistent.


### Can the quote be used for both the A.M. and P.M. times of the day?

If I'm adding a quote and I know what time of day the timestring is for, then I will only add it for that time. Otherwise, if it's vague enough, I'll use it for A.M. and P.M.

Example 1:
> At **8 o’clock** on Thursday morning Arthur didn't feel very good.
>
> —_The Hitchhiker’s Guide to the Galaxy_, Douglas Adams
  
Clearly, this quote should only be used for 08:00.

Example 2:
> The front doorbell rang at **one minute to ten**, and Karl answered it.
>
> —_Best Kept Secret_, Jeffrey Archer

This quote was only used for 9:59, but, unless you have read the book and know the context, it's vague enough that "__one minute to ten__" could refer to 9:59 or 21:59. I haven't read this book so I would update the CSV to use the quote for 21:59 too.

- This is one of those loosely-enforced criteria I mentioned.


### Does the quote mention more than one time of the day?

If a quote has more than one possible timestring, add new rows to the CSV for the other timestrings if they don't already exist.
  
Example 1:

> My watch lay on the dressing-table close by; glancing at it, I saw that the time was **twenty-five minutes to seven**. I had been told that the family breakfasted at nine, so I had nearly two-and-a-half hours of leisure. Of course, I would go out, and enjoy the freshness of the morning.
>
> —_Ravensdene Court_, J.S. Fletcher

This quote has two timestrings: one for 06:35, and one for 09:00. However, there was no entry for the quote at 09:00, so one should be added. Additionally, it is clear from the context of the quote that the time of day is morning, so the quote should only be used for 06:35 and 9:00, not 21:00 nor 18:35. Using the quote for 09:00, it would look like this:

> My watch lay on the dressing-table close by; glancing at it, I saw that the time was twenty-five minutes to seven. I had been told that the family breakfasted at **nine**, so I had nearly two-and-a-half hours of leisure. Of course, I would go out, and enjoy the freshness of the morning. 
>
> —_Ravensdene Court_, J.S. Fletcher

It is best to avoid the possibility of having the same quote be displayed back to back, even though the timestrings are different. There are three options on what to do in this situation:

1. Use this quote for one of the possible timestrings at most (best).
2. Split the quote up and/or shorten it so that the timestrings can be made into separate entries by themselves.
3. In the event that the timestrings are the only ones available for two or more back-to-back times, the quote may be used for multiple times.

Example 2:

> “Both women who died were killed in the morning, a little bit before ten o’clock.” I closed my eyes, trying to picture the reports Genosa had given me. “Right… **nine forty-seven** and nine forty-eight. They died at the same time.”
>
> —_Blood Rites_, Jim Butcher

> “Both women who died were killed in the morning, a little bit before ten o’clock.” I closed my eyes, trying to picture the reports Genosa had given me. “Right… nine forty-seven and **nine forty-eight**. They died at the same time.”
>
> —_Blood Rites_, Jim Butcher

This quote was being used for both 09:47 and 09:48. It _technically_ can be used for 10:00, but it should not be (see [Does the quote specify an exact hour and minute?](#does-the-quote-specify-an-exact-hour-and-minute) for an explanation).

Looking over the three options:

1. _Use the quote once_: It can be used for either 09:47 or 09:48.
2. _Split the quote up_: Not possible with this quote, since both timestrings are in the same sentence.
3. _The quote is the only option_: In the event that this quote was the only quote available for 09:47 _and_ 09:48, an exception is made and the quote may be used for both times.

For this quote, option 1 would be selected. The quote would be used only for 09:48 because there are ten possible quotes for 09:47 and only one for 09:48 (not including the quote itself).

  
### Does the quote require more or less context (i.e., a preceding and/or succeeding sentence)? Would adding more context enhance the quote?

The goal of each quote (in addition to telling the time) is that the reader can gather some understanding of the quote's context, even if they haven't read the book. Sometimes, a quote which only contains a sentance with the timestring doesn't provide the reader with enough context.

Example 1:
> There were only four words: ***Tomorrow morning. 2 o’clock***. —_Full Dark, No Stars_, Stephen King

The context of this sentence is not clear to the reader by itself. The four words could be words that someone spoke, wrote, or read. However, when preceding sentence is added, the context becomes clear: 

> Henry held out his hand for the note, which Victoria gave over in exchange for a Sweet Caporal. There were only four words: ***Tomorrow morning. 2 o’clock***.

Now, it is clear to the reader that the four words were written on a note that a character named Victoria traded to someone named Henry for a pack of Sweet Caporals (a brand of cigarettes).

There are also times when adding a preceding and/or succeeding sentance may enhance the quote, even when the sentance with the timestring provides enough context to the reader.

Example 2:

> It was **nine o’clock** when we finished breakfast and went out on the porch. —_The Great Gatsby_, F. Scott Fitzgerald

By itself, this quote does not require more context to understand it. However, we can include the succeeding sentence to provide a bit more information to the reader:

> It was **nine o’clock** when we finished breakfast and went out on the porch. The night had made a sharp difference in the weather, and there was an autumn flavor in the air. —_The Great Gatsby_, F. Scott Fitzgerald

When deciding whether or not to add additional (albeit unnecessary) context, it's important to consider the size of the clock's display. An extra sentence may enhance the quote, but depending on the overall length of the quote, the size of text on the display could be reduced making it harder to read the time.
- This is a very subjective decision, but I try to keep quotes between 4 and 8 lines long.


### Does the quote specify an exact hour and minute?

The strictness of this rule is dependent on a quote-to-quote basis and the wording that is used. If a quote's timestring could be interpreted as within ±1 minute of the time that is mentioned, such as "just past [**time**]," "just before [**time**]," or something similar, the quote may be used for the minute before/after the time that is mentioned.

If a quote's timestring is vauge, but could be inclusive of a specific time such as "around [**time**]", the quote may be used for the **time** that is mentioned. The important thing is that all non-specific quotes that are usable should be consistent in when they're used.

- "just past [**time**]" should only be used for the minute after the time that is mentioned.
- "just before [**time**]" and "nearly [**time**]" should only be used for the minute before the time that is mentioned.

Example 1:

> Shuya held his watch up to the moonlight. The finely crafted old model K. Hattori diver’s watch (a gift, like most of his possessions, with him living in an orphanage) read **just past 2:40**.
>
> —_Battle Royale_, Koushun Takami

This quote can be used for either 02:41, 02:40 (in which case the timestring should be "**2:40**"), or both, in the event that it is the only option for both times.
- I chose to use it for 02:41, since 02:40 already had two possible quotes and 02:41 only had one.

Example 2:

> Raymond came back with Masson **around one-thirty**. His arm was bandaged up and he had an adhesive plaster on the corner of his mouth. The doctor had told him it was nothing, but Raymond looked pretty grim. Masson tried to make him laugh. But he still wouldn't say anything.
>
> —_The Stranger_, Albert Camus

This quote was originally used for 13:31. Vauge language such as "around" leaves too much room for interpretation and doesn't tell the reader what time it actually is. However, because "around" is inclusive of 13:30, it is valid to change the timestring to be "**one-thirty**".

> Raymond came back with Masson around **one-thirty**. His arm was bandaged up and he had an adhesive plaster on the corner of his mouth. The doctor had told him it was nothing, but Raymond looked pretty grim. Masson tried to make him laugh. But he still wouldn't say anything.
>
> —_The Stranger_, Albert Camus

Example 3:

> When Odell arrived back at the hotel **a few minutes after four**, the first thing he did was order a large flask of hot fruit punch before walking out onto the veranda to take up his post.
>
> —_Paths of Glory_, Jeffrey Archer

This quote was used for 16:03. Similar to the previous example the word "few" it too vague for this to be a timestring. However, the language of this timestring specifies that the time is _after_ 16:00, and therefore should not be used for 16:00 either. 

- Though this quote could be used for 16:00 (with the timestring being "**four**"), I opted to delete the quote since 16:00 has over 50 other options. If 16:00 only had a few quotes (⪅3), I'd use it for that time.


### Is the timestring a timestamp?

Quotes whose timestring is used for things like a timestamp in a journal entry, the title of a chapter, or timestamping a new chapter should be avoided if possible.
- There are currently some times that only have one quote option, whose context falls under this category, so they can't be removed. See the "[Times that Need a Better Quote](#times-that-need-a-better-quote)" section.

Example 1:

> Sunday, April 5
>
> **6:49 A.M.**
>
> Alexa Hampton was awakened by a sensation in her chest. The alarm wasn't set to go off for another eleven minutes, but she knew her sleep was finished.
>
> —_Syndrome_, Thomas Hoover

Example 2:

> **9:54** This is sheer torture. My arms have never ached so much in my entire life. The blankets weigh a ton, and the sheets won’t go straight and I have no idea how to do the wretched corners. How do chambermaids do it?
>
> —_The Undomestic Goddess_, Sophie Kinsella

Example 3:

> CHAPTER 122. **Midnight** Aloft.—Thunder and Lightning.
>
> (*The main-top-sail yard.—Tashtego passing new lashings around it*.)
> "Um, um, um. Stop that thunder! Plenty too much thunder up here."
>
> —_Moby-Dick; or, The Whale_, Herman Melville


# Formatting Quotes

This section covers how to correctly puntuctuate quotes and format them with things like italic and bold text.

### Using the correct characters for punctuation marks

The left double quotation mark (`“`, `U+201C`) and right double quotation mark (`”`, `U+201D`) should be used instead of the double quotation mark (`"`, `U+0022`).

- Incorrect: 
    > "It was **ten minutes past one**." "You are sure of that?" —_Death on the Nile_, Agatha Christie
- Correct:
    > “It was **ten minutes past one**.” “You are sure of that?” —_Death on the Nile_, Agatha Christie

Similarly, use the left single quotation mark (`‘`, `U+2018`) and right single quotation mark (`’`, `U+2019`) instead of the single quotation mark/apostrophe (`'`, U+0027).

- Incorrect:
    > He'd put a handful of dried raisins in a cloth in his pocket and at **noon** they sat in the dead grass by the side of the road and ate them. —_The Road_, Cormac McCarthy
- Correct:
    > He’d put a handful of dried raisins in a cloth in his pocket and at **noon** they sat in the dead grass by the side of the road and ate them. —_The Road_, Cormac McCarthy

Other punctuation should use the correct unicode character, such as en dashes (`–`, `U+2013`), em dashes (`—`, `U+2014`), and horizontal ellipsis (`…`, `U+2026`).

- Incorrect (uses three full stops/periods):
    > “Hickock, 33 years old, died first, at 12:41 A.M.; Smith, 36, died at 1:19 ...” —_In Cold Blood_, Truman Capote
- Correct (uses ellipsis):
    > “Hickock, 33 years old, died first, at 12:41 A.M.; Smith, 36, died at 1:19 …” —_In Cold Blood_, Truman Capote


- Incorrect (uses two hyphens):
    > But by nine, when the boys finished work--during which they noticed nothing amiss—the sun had risen, delivering another day of pheasant-season perfection. —_In Cold Blood_, Truman Capote
- Correct (uses em dash)
    > But by nine, when the boys finished work—during which they noticed nothing amiss—the sun had risen, delivering another day of pheasant-season perfection. —_In Cold Blood_, Truman Capote


## Text Formatting

In some instances, it is worth preserving some or all of a quote's original formatting. Text can be formatted by wrapping one or more characters with a formatting delimiter.


**Quick Reference Table**

| Delimiter                                    | Description                                                                                                                     |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `_` (`U+005F`, Underscore)                   | _Italicizes_ text                                                                                                               |
| `*` (`U+002A`, Asterisk)                     | **Bolds** text                                                                                                                  |
| `*_`                                         | Makes text ***italic and bold***                                                                                                |
| `\n` (`U+000A`, End of Line, or just `"\n"`) | Moves any/all succeeding characters to the next line of text (any text that doesn't fit on the new line is wrapped like normal) |
| `\` (U+005C, Reverse Solidus/Backslash)      | Renders the succeeding character as the string literal version of itself.                                                       |

### Italic `_` (U+005F, Low Line/Underscore)

Wrap text with this character to _italicize_ it.
- This may be combined with the bold delimiter to make the text ***italic and bold***.

For example, a `quote` column in the CSV stores:

> Henry held out his hand for the note, which Victoria gave over in exchange for a Sweet Caporal. There were only four words: \_Tomorrow morning. 2 o’clock\_.

Which will be formatted as:

<p align="center">
    <img src="images/italic-formatting.png" height="400"/>
</p>

### Bold `*` (U+002A, Asterisk)

Wrap text with this character to **bold** it.
- This may be combined with the bold delimiter to make the text ***italic and bold***.

There aren't any quotes yet where the bold delimiter has been needed, but I have added it as an option for future quotes. It is also used when an error message is printed to the screen.

Here's an example: 

> This is an example of \*bold\* text.

<p align="center">
    <img src="images/bold-formatting.png" height="400"/>
</p>

### Italic and Bold

Text can be wrapped with both the italic and bold delimiters to make it ***italic and bold***.

There aren't any quotes yet where the bold delimiter has been needed, but I have added it as an option for future quotes.

Here's an example:

> This is an example of \_\*italic and bold\*\_ text.

<p align="center">
    <img src="images/italic-bold-formatting.png" height="400"/>
</p>

### Move Text to a New Line `\n` (U+000A, End of Line)

Any succeeding characters in a word after this character are put on a new line.

For example, a `quote` column in the CSV stores:

> He smiled to himself and went to his office and waited for the telephone call that he knew would come. \nIt came at two o’clock that afternoon.

<p align="center">
    <img src="images/newline-comparison.png" height="400"/>
</p>

This delimiter can be used in succession of itself to add white space between lines of text.

For example, a `quote` column in the CSV stores:

> A full one hundred meters down the slope, Kazuo Kiriyama didn't look back. Instead, he glanced down at his watch. \n\nThe second hand had just made its seventh click past five.

<p align="center">
    <img src="images/double-newline-comparison.png" height="400"/>
</p>

### Escape Character `\` (U+005C, Reverse Solidus/Backslash)

Add this character before a formatting delimiter to render the literal version of it.

For example, a `quote` column in the CSV stores:

> “I will be a sonofa\\\*\\\*\\\*\\\*h if he ain’t in here at eleven-thirty at night, fartin’ around in the dark with a pair of scissors and a paper sack.”

Which will be formatted as:

<p align="center">
    <img src="images/escape-character-formatting.png" height="400"/>
</p>


# Times that Need a Better Quote
<!--<h3>Times that Need a Better Quote</h3>-->

The tables below outline times where all of the following are true:
- There is only one quote for that time.
- The quote doesn't match the criteria listed in [Quote Criteria](#quote-criteria).
- The quote cannot be removed since it's the only option for that time.

| 00:00 | 01:00 | 02:00 | 03:00 | 04:00 | 05:00 | 06:00 | 07:00 | 08:00 | 09:00 | 10:00 | 11:00 |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| 00:57 |       |       |       |       | 05:26 | 06:02 | 07:02 | 08:02 | 09:08 | 10:16 | 11:28 |
|       |       |       |       |       | 05:31 | 06:49 | 07:08 |       | 09:38 | 10:19 |       |
|       |       |       |       |       |       |       | 07:16 |       |       |       |       |
|       |       |       |       |       |       |       | 07:17 |       |       |       |       |
|       |       |       |       |       |       |       | 07:22 |       |       |       |       |
|       |       |       |       |       |       |       | 07:36 |       |       |       |       |
|       |       |       |       |       |       |       | 07:48 |       |       |       |       |

| 12:00 | 13:00 | 14:00 | 15:00 | 16:00 | 17:00 | 18:00 | 19:00 | 20:00 | 21:00 | 22:00 | 23:00 |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| 12:09 | 13:18 | 14:04 | 15:29 | 16:16 | 17:34 | 18:04 | 19:44 | 20:17 | 21:09 | 22:49 | 23:24 |
| 12:21 | 13:26 | 14:05 |       | 16:21 |       | 18:08 |       | 20:23 | 21:46 |       |       |
| 12:31 | 13:56 |       |       | 16:22 |       | 18:21 |       | 20:36 | 21:52 |       |       |
| 12:57 |       |       |       | 16:31 |       | 18:49 |       |       |       |       |       |
