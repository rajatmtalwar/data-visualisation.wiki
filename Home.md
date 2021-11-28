# Testing wiki on this repo. That's it!

> Welcome to the data-visualisation wiki!

This is a landing page for app.
Link to UI Home
[UI Home](https://github.com/rajatmtalwar/data-visualisation/wiki/Ui-Home)

Colons can be used to align columns.

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |
| zebra stripes | are neat      |    $1 |
| zebra stripes | are neat      |    $1 |

There must be at least 3 dashes separating each header cell.
The outer pipes (|) are optional, and you don't need to make the 
raw Markdown line up prettily. You can also use inline Markdown. `code`
```
function Home(): ReactElement {
  const [md, setMd] = useState<string>("");
  return (
    <div className={`grid grid-cols-2 gap-3 m-4`}>
      <Editor
        onChange={(event) => {
          setMd(event.target.value);
        }}
      />
      <div>
        <ReactMarkdown>{md}</ReactMarkdown>
      </div>
    </div>
  );
}
```



Markdown | Less | Pretty
-------- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3
