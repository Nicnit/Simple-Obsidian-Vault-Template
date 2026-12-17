
**<% moment(tp.file.title, 'YYYY-MM-DD').format('dddd · MMMM Do, YYYY') %>** ·  [[<% moment(tp.file.title, 'YYYY-MM-DD').subtract(1, 'd').format('YYYY-MM-DD') %>|← Yesterday]]  ·  [[<% moment(tp.file.title, 'YYYY-MM-DD').add(1, 'd').format('YYYY-MM-DD') %>|Tomorrow →]]
<%*
const dailiesFile = tp.file.find_tfile("Dailies");
const raw = dailiesFile ? await app.vault.read(dailiesFile) : "";
const secMatch = raw.match(/(^|\n)##\s*Daily Tasks[\s\S]*?(?=\n##\s|$)/i);
let lines = [];
if (secMatch) {
  lines = secMatch[0].split("\n").filter(l => /^\s*[-*]\s*\[\s\]\s+/.test(l));
}
if (lines.length) tR += "\n> [!list]+ 🔁 Daily Tasks\n" + lines.map(l => "> " + l).join("\n") + "\n";
%>
> [!todo]+ Weekish
> ```tasks
> not done
> due after <% tp.date.now("YYYY-MM-DD", -2) %>
> due before <% tp.date.now("YYYY-MM-DD", 10) %>
> sort by due date
> sort by priority
> sort by path
> limit 50
> ```

> [!warning]+ Overdue
> ```tasks
> not done
> due before <% tp.date.now("YYYY-MM-DD") %>
> sort by due date
> sort by priority
> ```

> [!quote]- Recent Daily Notes
> ```dataviewjs
> const daysBack = 9;
> // Number of days to look back
> 
> const here = moment(dv.current().file.name, "YYYY-MM-DD");
> if (!here.isValid()) {
>   dv.paragraph("_Filename is not in `YYYY-MM-DD` format — skipping._");
> } else {
>   let shown = 0;
>   for (let i = 1; i <= daysBack; i++) {
>     const day = here.clone().subtract(i, "d");
>     const date = day.format("YYYY-MM-DD");
>     const file = app.metadataCache.getFirstLinkpathDest(date, dv.current().file.path);
>     if (!file) continue;
>     const raw = await app.vault.read(file);
>     const m = raw.match(/^#{1,6}\s*Notes[ \t]*\n([\s\S]*?)(?=\n#{1,6}\s*New Tasks|\n---\s*\n|(?![\s\S]))/im); const body = m && m[1].trim();
>     if (!body) continue;
>     dv.header(4, `${day.format("ddd, MMM D")} · [[${date}]]`);
>     dv.paragraph(body);
>     shown++;
>   }
>   if (!shown) dv.paragraph(`_No daily notes in the last ${daysBack} day(s)._`);
> }
> ```

## Notes


## New Tasks


---

> [!success]- Done Today
> ```tasks
> done <% tp.date.now("YYYY-MM-DD") %>
> hide due date
> hide backlink
> ```

> [!todo]- Soon · within a week
> ```tasks
> not done
> due after <% tp.date.now("YYYY-MM-DD", 2) %>
> due before <% tp.date.now("YYYY-MM-DD", 7) %>
> sort by priority
> sort by path
> limit 20
> ```

> [!summary]- All Open · by Priority
> ```tasks
> not done
> (no due date) OR (due on or after <% tp.date.now("YYYY-MM-DD") %>)
> (NOT (tags include #daily-task))
> group by priority
> sort by priority
> sort by due date
> hide task count
> show priority
> show due date
> ```

> [!summary]- All Open · by File
> ```tasks
> not done
> (no due date) OR (due on or after <% tp.date.now("YYYY-MM-DD") %>)
> (NOT (tags include #daily-task))
> group by filename
> sort by priority
> sort by due date
> hide task count
> show priority
> show due date
> ```