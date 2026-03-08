This page lists the options available for the `--config`/`-c` argument.  
To use the options, just type them in sequence after the `--config`/`-c` argument, within quotation marks.

Example usage:
`json2sharp -i SomeFile.json -c "csharp class internal ntj set"`

## Supported Languages

| Language          | Argument                   |
|:------------------|:---------------------------|
| [C#](#c)          | `cs` or `csharp` (default) |
| [Java](#java)     | `java`                     |
| [Kotlin](#kotlin) | `kt` or `kotlin`           |
| [Python](#python) | `py` or `python`           |

## Language Options

### C#
<table>
    <tr>
        <td><b>Language</b></td>
        <td><code>cs</code> or <code>csharp</code></td>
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
        <td rowspan="3">Serialization Attribute</td>
        <td><code>stj</code> or <code>systemtextjson</code> (default)</td>
    </tr>
    <tr>
        <td><code>ntj</code> or <code>newtonsoft</code> or <code>newtonsoftjson</code></td>
    </tr>
    <tr>
        <td><code>noatt</code> or <code>noattribute</code></td>
    </tr>
    <tr>
        <td rowspan="2">Required Property</td>
        <td><code>required</code> (default)</td>
    </tr>
    <tr>
        <td><code>notrequired</code></td>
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
        <td rowspan="2">Indentation Character</td>
        <td><code>space</code> (default)</td>
    </tr>
    <tr>
        <td><code>tab</code></td>
    </tr>
    <tr>
        <td>Indentation Character Amount</td>
        <td><code>ind:4</code> (default - change the number to get more or less indentation)</td>
    </tr>
</table>

### Java
<table>
    <tr>
        <td><b>Language</b></td>
        <td><code>java</code></td>
    </tr>
    <tr>
        <td rowspan="2">Structure</td>
        <td><code>record</code> (default)</td>
    </tr>
    <tr>
        <td><code>class</code></td>
    </tr>
    <tr>
        <td rowspan="4">Serialization Annotation</td>
        <td><code>jackson</code> (default)</td>
    </tr>
    <tr>
        <td><code>gson</code></td>
    </tr>
    <tr>
        <td><code>moshi</code></td>
    </tr>
    <tr>
        <td><code>noann</code> or <code>noannotation</code></td>
    </tr>
    <tr>
        <td rowspan="6">Nullability Annotation</td>
        <td><code>nonull</code> or <code>nonullability</code> (default)</td>
    </tr>
    <tr>
        <td><code>jakarta</code></td>
    </tr>
    <tr>
        <td><code>jspecify</code></td>
    </tr>
    <tr>
        <td><code>jetbrains</code></td>
    </tr>
    <tr>
        <td><code>lombok</code></td>
    </tr>
    <tr>
        <td><code>findbugs</code></td>
    </tr>
    <tr>
        <td rowspan="2">Indentation Character</td>
        <td><code>space</code> (default)</td>
    </tr>
    <tr>
        <td><code>tab</code></td>
    </tr>
    <tr>
        <td>Indentation Character Amount</td>
        <td><code>ind:4</code> (default - change the number to get more or less indentation)</td>
    </tr>
</table>

### Kotlin
<table>
    <tr>
        <td><b>Language</b></td>
        <td><code>kt</code> or <code>kotlin</code></td>
    </tr>
    <tr>
        <td rowspan="5">Serialization Annotation</td>
        <td><code>kotlinx</code> (default)</td>
    </tr>
    <tr>
        <td><code>jackson</code></td>
    </tr>
    <tr>
        <td><code>gson</code></td>
    </tr>
    <tr>
        <td><code>moshi</code></td>
    </tr>
    <tr>
        <td><code>noann</code> or <code>noannotation</code></td>
    </tr>
    <tr>
        <td rowspan="2">Indentation Character</td>
        <td><code>space</code> (default)</td>
    </tr>
    <tr>
        <td><code>tab</code></td>
    </tr>
    <tr>
        <td>Indentation Character Amount</td>
        <td><code>ind:4</code> (default - change the number to get more or less indentation)</td>
    </tr>
</table>

### Python
<table>
    <tr>
        <td><b>Language</b></td>
        <td><code>py</code> or <code>python</code></td>
    </tr>
    <tr>
        <td rowspan="3">Structure</td>
        <td><code>dc</code> or <code>dataclass</code> (default)</td>
    </tr>
    <tr>
        <td><code>pyd</code> or <code>pydantic</code></td>
    </tr>
    <tr>
        <td><code>class</code></td>
    </tr>
    <tr>
    <tr>
        <td rowspan="2">Type Hints</td>
        <td><code>th</code> or <code>typehints</code> (default)</td>
    </tr>
    <tr>
        <td><code>nth</code> or <code>notypehints</code></td>
    </tr>
    <tr>
        <td rowspan="2">Nullable Type Hints</td>
        <td><code>nopt</code> or <code>nopotional</code> (default)</td>
    </tr>
    <tr>
        <td><code>opt</code> or <code>optional</code></td>
    </tr>
    <tr>
        <td rowspan="2">Indentation Character</td>
        <td><code>space</code> (default)</td>
    </tr>
    <tr>
        <td><code>tab</code></td>
    </tr>
    <tr>
        <td>Indentation Character Amount</td>
        <td><code>ind:4</code> (default - change the number to get more or less indentation)</td>
    </tr>
</table>