Every Restyler is described by a file at `{name}/info.yaml` in this repository. This page
documents that file.

## Minimal example

```yaml
name: foo
version_cmd: |
  foo --version
```

## Maximal example

```yaml
enabled: false
auto_enable:
  config_patterns:
    - ".foo.yaml"
    - ".foo/*.yaml"
  group:
    name: "Foos"
    priority: 10
name: foo
version_cmd: |
  foo --version
command:
  - foo
arguments: []
include: []
interpreters: []
supports_arg_sep: true
supports_multiple_path: true
run_as_filter: false
documentation: []
metadata:
  languages: []
  tests:
    - name: Description of this test case
      support:
        path: x.conf
        contents: |
          Content for x.conf
      extension: .foo
      contents: |
        Content before fixing
      restyled: |
        Content after fixing
```

## Schema Details

| Key                                 | Type            | Default value | Details                                                                                                                                                          |
| ----------------------------------- | --------------- | ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enabled`                           | `bool`          | `false`       | Run in the default configuration? **Deprecated**, prefer `auto_enable`                                                                                      |
| `auto_enable`                       | AutoEnable      | | See below |
| `auto_enable.config_patterns`       | `[Glob]`        | | |
| `auto_enable.group`                 | AutoEnableGroup | | |
| `auto_enable.group.name`            | `string`        | required | |
| `auto_enable.group.priority`        | `number`        | required | |
| `name`                              | `string`        | **required**  | Unique name for this Restyler                                                                                                                                    |
| `version_cmd`\*                   | `string`        |               | A command to run to get the Restyler's version                                                                                                                   |
| `version`                           | `string`        |               | An explicit version to use (overrides `version_cmd`)                                                                                                             |
| `command`                           | `[string]`      | `[$name]`     | Auto-formatting command, and any "all the time" argument (e.g. `--inplace`)                                                                                      |
| `arguments`                         | `[string]`      | `[]`          | Additional arguments to include by default, but not required to function                                                                                         |
| `include`                           | `[pattern]`     | `[]`          | [Include Patterns](http://docs.restyled.io/restyler/restyler-0.2.0.0/Restyler-Config-Include.html) to match files this Restyler should operate on                |
| `interpreters`                      | `[interpreter]` | `[]`          | [Interpreters](http://docs.restyled.io/restyler/restyler-0.2.0.0/Restyler-Config-Interpreter.html) to match extension-less files this Restyler should operate on |
| `supports_arg_sep`                  | `bool`          | `true`        | Does this Restyler support `--` to separate paths from options?                                                                                                  |
| `supports_multiple_path`            | `bool`          | `true`        | Does this Restyler accept multiple paths at once?                                                                                                                |
| `run_as_filter`                     | `bool`          | `false`       | Capture the tool's `stdout` and rewrite the file ourselves?                                                                                                      |
| `documentation`                     | `[string]`      | `[]`          | URLs to documentation that is useful during configuration or trouble-shooting                                                                                    |
| `metadata`                          | `Metadata`      |               |
| `metadata.languages`                | `[string]`      | `[]`          | Free-form names of languages this Restyler supports                                                                                                              |
| `metadata.tests`                    | `[Test]`        | `[]`          |                                                                                                                                                                  |
| `metadata.tests[].name`             | `string`        | `Test #{n}`   | Descriptive name for the test                                                                                                                                    |
| `metadata.tests[].support`\*\*      | `Support`       | none          | Support file (e.g. `.rubocop.yaml`) needed for the test                                                                                                          |
| `metadata.tests[].support.path`     | `string`        | **required**  | Name of the file                                                                                                                                                 |
| `metadata.tests[].support.contents` | `string`        | **required**  | Contents of the file                                                                                                                                             |
| `metadata.tests[].extension`        | `string`        | `.temp`       | Extension to use for restyled file                                                                                                                               |
| `metadata.tests[].contents`         | `string`        | **required**  | Content to be restyled as the test                                                                                                                               |
| `metadata.tests[].restyled`         | `string`        | **required**  | Expected content after restyling                                                                                                                                 |

## Auto Enable

The `auto_enable` key is used to control when the Restyler is automatically enabled for a project. When an `auto_enabled` key is present, the `enabled` key should be removed. This is because `auto_enable` will override it to enabled _or not_, and we want that to be the only way that enabling is decided (not by falling back to some underlying `enabled` key).

Declaring the key as an object with no properties means to unconditionally enable:

```yaml
auto_enable: {}
```

This has the same affect as `enabled: true`.

Providing the `config_patterns` key means to enable if a path exists matching any of the patterns:

```yaml
auto_enable:
  config_patterns: [...]
```

This condition is checked first, and if auto-enabling occurs, no other conditions are checked. Otherwise, additional keys can be used. For example, the `group` key declares the Restyler as part of a named group:

```yaml
auto_enable:
  group:
    name: "..."
    priority: 
```

Only one Restyler in a group should be enabled at a time (assuming not configuration files were found). Restyled will enable the one with the highest `group.priority`, unless the user has explicitly enabled members of the group herself.

---

\*: One of `version_cmd` (preferred) or `version` is required

\**: A `tests[].support` file will be present for all test cases if any test case defines it
