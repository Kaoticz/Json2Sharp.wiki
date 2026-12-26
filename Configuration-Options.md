This page lists the options available for the `--config`/`-c` argument.  
To use the options, just type them in sequence after the `--config`/`-c` argument, within quotation marks.

Example usage:
`json2sharp -i SomeFile.json -c "csharp class internal ntj set"`

Options are not case-sensitive, except for the names after `dict:`, and can be typed in any order. Options that are invalid or contradict each other are rejected, see [Validation](#validation).

## Supported Languages

| Language                  | Argument                   |
|:--------------------------|:---------------------------|
| [C#](#c)                  | `cs` or `csharp` (default) |
| [Java](#java)             | `java`                     |
| [Kotlin](#kotlin)         | `kt` or `kotlin`           |
| [Python](#python)         | `py` or `python`           |
| [Rust](#rust)             | `rs` or `rust`             |
| [TypeScript](#typescript) | `ts` or `typescript`       |

## Global Options

These options work the same way in all languages, except where noted.

<table>
    <tr>
        <td rowspan="2">Date Detection<br>(in TypeScript, <code>zod</code> only)</td>
        <td><code>date</code> (default)</td>
    </tr>
    <tr>
        <td><code>nodate</code></td>
    </tr>
    <tr>
        <td rowspan="2">GUID Detection<br>(in TypeScript, <code>zod</code> only)</td>
        <td><code>guid</code> (default)</td>
    </tr>
    <tr>
        <td><code>noguid</code></td>
    </tr>
    <tr>
        <td rowspan="2">Duration Detection<br>(C#, Java and Kotlin only)</td>
        <td><code>duration</code> (default)</td>
    </tr>
    <tr>
        <td><code>noduration</code></td>
    </tr>
    <tr>
        <td rowspan="2">Identical Types</td>
        <td><code>nomerge</code> (default)</td>
    </tr>
    <tr>
        <td><code>merge</code></td>
    </tr>
    <tr>
        <td rowspan="2">Dictionary Detection</td>
        <td><code>dict</code> (default)</td>
    </tr>
    <tr>
        <td><code>nodict</code></td>
    </tr>
    <tr>
        <td>Dictionary Names</td>
        <td><code>dict:</code> followed by the comma-separated names of the properties that are always dictionaries, such as <code>dict:users,orders</code> (default - none)</td>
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
        <td><code>ind:4</code> (default - change the number to get more or less indentation, up to 16)</td>
    </tr>
</table>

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
        <td rowspan="2">Accessibility</td>
        <td><code>public</code> (default)</td>
    </tr>
    <tr>
        <td><code>internal</code></td>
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
        <td rowspan="2">Kotlinx Type Handling</td>
        <td><code>contextual</code> (default)</td>
    </tr>
    <tr>
        <td><code>builtin</code></td>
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
        <td rowspan="2">Type Hints</td>
        <td><code>th</code> or <code>typehints</code> (default)</td>
    </tr>
    <tr>
        <td><code>nth</code> or <code>notypehints</code></td>
    </tr>
    <tr>
        <td rowspan="2">Nullable Type Hints</td>
        <td><code>nopt</code> or <code>nooptional</code> (default)</td>
    </tr>
    <tr>
        <td><code>opt</code> or <code>optional</code></td>
    </tr>
</table>

### Rust
<table>
    <tr>
        <td><b>Language</b></td>
        <td><code>rs</code> or <code>rust</code></td>
    </tr>
    <tr>
        <td rowspan="3">Visibility</td>
        <td><code>pub</code> (default)</td>
    </tr>
    <tr>
        <td><code>crate</code></td>
    </tr>
    <tr>
        <td><code>private</code></td>
    </tr>
    <tr>
        <td>Derives</td>
        <td><code>derive:debug,clone,partialeq</code> (default - change the comma-separated list to derive other traits, or use <code>derive:</code> to derive none)<br>Available traits: <code>debug</code>, <code>clone</code>, <code>partialeq</code>, <code>eq</code>, <code>hash</code>, <code>default</code></td>
    </tr>
</table>

### TypeScript
<table>
    <tr>
        <td><b>Language</b></td>
        <td><code>ts</code> or <code>typescript</code></td>
    </tr>
    <tr>
        <td rowspan="3">Structure</td>
        <td><code>interface</code> (default)</td>
    </tr>
    <tr>
        <td><code>type</code></td>
    </tr>
    <tr>
        <td><code>zod</code> (needs Zod 4)</td>
    </tr>
    <tr>
        <td rowspan="2">Export</td>
        <td><code>export</code> (default)</td>
    </tr>
    <tr>
        <td><code>noexport</code></td>
    </tr>
    <tr>
        <td rowspan="2">Mutability</td>
        <td><code>mutable</code> (default)</td>
    </tr>
    <tr>
        <td><code>readonly</code> (with <code>zod</code>, the parsed data is also frozen at run time)</td>
    </tr>
    <tr>
        <td rowspan="2">Unknown Type</td>
        <td><code>unknown</code> (default)</td>
    </tr>
    <tr>
        <td><code>any</code></td>
    </tr>
    <tr>
        <td rowspan="2">Zod Dates<br>(<code>zod</code> only)</td>
        <td><code>isodate</code> (default - dates are validated, but remain strings)</td>
    </tr>
    <tr>
        <td><code>jsdate</code> (dates with a time and an offset are converted to <code>Date</code>, all others remain strings)</td>
    </tr>
</table>

With `interface` and `type`, dates and GUIDs are always `string`, because `JSON.parse` does not convert them.

With `noexport`, files that have interfaces or type aliases are global scripts to TypeScript. Types with the name of a built-in one, such as `Node`, can clash or be merged with it.

## Validation

If there is a problem with the options, `json2sharp` prints all problems it found and exits with code `3`.

The following is rejected:
- Options that do not exist.
- Options that belong to another language, such as `pydantic` with C#. C# is the selected language when none is specified.
- Different options of the same group, such as `class struct`, `ind:2 ind:8` or more than one language.
- Indentation amounts that are not a whole number from 0 to 16, such as `ind:abc`, `ind:-1` or `ind:17`.
- Rust traits that are not in the list of available traits.
- `dict:` without any name.
- Options that have no effect when used together:

| Language   | Options                              | Cannot be used with                                                                  |
|:-----------|:-------------------------------------|:-------------------------------------------------------------------------------------|
| C#         | `sealed` or `notsealed`              | `struct`                                                                             |
| C#         | `notrequired`                        | `record` with `init`, which are the defaults. Use `class`, `struct` or `set` with it |
| Kotlin     | `contextual` or `builtin`            | `jackson`, `gson`, `moshi`, `noann` or `noannotation`                                |
| Python     | `nth` or `notypehints`               | `dc`, `dataclass`, `pyd`, `pydantic`, `opt` or `optional`                            |
| TypeScript | `date`, `nodate`, `guid` or `noguid` | `interface`, which is the default, or `type`. Use `zod` with it                      |
| TypeScript | `isodate` or `jsdate`                | `interface`, which is the default, `type` or `nodate`. Use `zod` with it             |

Repeating an option is allowed, and so is using different names for the same option. For example, `ntj newtonsoft` is the same as `ntj`.

### Other Arguments

These problems also exit with code `3`:
- Using `--json`/`-j` and `--input`/`-i` at the same time.
- Blank values for `--input`/`-i`, `--output`/`-o`, `--name`/`-n`, `--json`/`-j` or `--config`/`-c`. A completely empty `--input`/`-i` exits with code `1` instead.
- A `--name`/`-n` that is not a valid type name in the selected language: it has to be an identifier that is neither a keyword nor a name used by the generated code, such as `String` or `List`. Valid names are used exactly as they were typed, even if their casing is unusual.
- An `--output`/`-o` path that ends with the file extension of another supported language, such as `Thing.py` when the selected language is C#. If the path has no extension, or has one that does not belong to a supported language, the correct extension is added to it.

The name of the root type is defined by the first of these that was provided:
1. The value of `--name`/`-n`.
2. The file name of `--output`/`-o`.
3. The file name of `--input`/`-i`.
4. `Root`.

File names are converted to a valid type name, in the same way as the names of nested types. For example, `my-file.json` becomes `MyFile`, and `2024.json` becomes `_2024`. If the result is reserved by the language, it is prefixed with `Root`, so `string.json` becomes `RootString` in C#.

The JSON data must have at least one property. Inputs such as `{}` and `[{}]` exit with code `1`, because there is nothing to infer a type from.
