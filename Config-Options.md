This page lists the options available for the `--config`/`-c` argument.  
To use the options, just type them in sequence after the `--config`/`-c` argument.

Example usage:
`json2sharp -i SomeFile.json -c csharp class internal ntj set`

## Supported Languages

| Language           |
|:-------------------|
| `csharp` (default) |

## Language Options

### csharp
<table>
    <tr>
        <td><b>Language</b></td>
        <td><code>csharp</code></td>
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