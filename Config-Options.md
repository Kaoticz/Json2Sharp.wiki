This page lists the settings available for the `--config`/`-c` option.

Example usage:
`json2sharp -i SomeFile.json -c csharp class internal ntj set`

Supported languages:

| Language           |
|:-------------------|
| `csharp` (default) |

Language options:

<table>
    <tr>
        <td><b>csharp</b></td>
        <td></td>
    </tr>
    <tr>
        <td rowspan="3">Structure</td>
        <td><code>record</code> (default)</td>
    </tr>
    <tr>
        <td><code>class</code></td>
    </tr>
    <tr>
        <td><code>struct</code></td>
    </tr>
    <tr>
        <td rowspan="6">Accessibility</td>
        <td><code>public</code> (default)</td>
    </tr>
    <tr>
        <td><code>internal</code></td>
    </tr>
    <tr>
        <td><code>protected</code></td>
    </tr>
    <tr>
        <td><code>private</code></td>
    </tr>
    <tr>
        <td><code>protectedinternal</code></td>
    </tr>
    <tr>
        <td><code>privateprotected</code></td>
    </tr>
    <tr>
        <td rowspan="2">Serializer</td>
        <td><code>stj</code> or <code>systemtextjson</code> (default)</td>
    </tr>
    <tr>
        <td><code>ntj</code> or <code>newtonsoft</code> or <code>newtonsoftjson</code></td>
    </tr>
    <tr>
        <td rowspan="2">Setter</td>
        <td><code>init</code> (default)</td>
    </tr>
    <tr>
        <td><code>set</code></td>
    </tr>
    <tr>
        <td rowspan="2">Sealed</td>
        <td><code>sealed</code> (default)</td>
    </tr>
    <tr>
        <td><code>notsealed</code></td>
    </tr>
    <tr>
        <td rowspan="2">Indentation</td>
        <td><code>space</code> (default)</td>
    </tr>
    <tr>
        <td><code>tab</code></td>
    </tr>
</table>