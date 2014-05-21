Configuration files are `INI`-like files that use notion of the sections (`[section]`) and relevant
subsections (`[[subsection]]`). Sections and subsections specify the relationship between various
parts of the system. Main top-level sections used in the configuration are:
- `group` - all settings related to a specific component or group of components
- `table` and `sysTable` - data flow and data model settings
- `user`, `technicalUser`, and `userGroup` – access related parameters

Subsections are context specific but always describe component within the system. Each
configuration variable has to be declared in the schema definition file as a tuple of type and (optionally) the default value, for example:

```ini
cfg.timeout = <type(INT), default(1000)>
```

- `type` – mandatory part; it is an equivalent of the standard data type declaration; (please see
  [Available data types](../wiki/Available-data-types) for a list of
  all available data types);
- `default` – optional; default value to be used if variable definition is not present in
  appropriate configuration file

Next: [Configuration files (*.cfg)](../wiki/Configuration-file-(*.cfg))
