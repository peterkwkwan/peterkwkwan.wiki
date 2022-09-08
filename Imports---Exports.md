## `named` exports vs `default` exports

- In our projects, use `named` exports!
- It is better to have a **single unified** convention than two. You can avoid using `default` exports, but avoiding `named` exports is a lot harder! (You can only have ONE `default` export per file)

### Benefits of using `named` exports
- You can have as many `named` exports as you want in a file
- You can rename `named` exports to avoid naming conflicts
- You must use the same name in the import as the export (enforces consistency), which leads to the next benefit . . .
- You can easily search across your entire project for the export name to find every file where it is imported. With `default` export, since the name can change in the import, this can cause missing or inaccurate results

### Benefits of using `default` exports
- You save an extra 2 seconds by not adding the `named` import curly braces `{ . . . }`

TL;DR Don't be lazy, use `named` exports.

------
#### Additional reading:
- [Avoid ES6 Default Exports](https://rajeshnaroth.medium.com/avoid-es6-default-exports-a24142978a7a)
- [ES Modules: Using Named Exports as the Default Export](https://medium.com/@timoxley/named-exports-as-the-default-export-api-670b1b554f65)
- [Understanding the Difference Between Named and Default Exports in React](https://betterprogramming.pub/understanding-the-difference-between-named-and-default-exports-in-react-2d253ca9fc22#:~:text=Exports%20without%20a%20default%20tag,are%20not%20React%2Dcentric%20ideas.)
- [Default Exports = Bad](https://ilikekillnerds.com/2019/08/default-exports-bad/)