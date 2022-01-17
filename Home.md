## How to use

### Add package
...
dotnet add package gravatar
...
#### Code
... csharp

`using Gravatar;`

`namespace Gravatar`
`{   `
    `public class MyClass`
    `{`
        `public void MyMethod(string email)`
        `{`
            `var gravatar = email.ToGravatar();`
        `}`
    `}`
`}`
