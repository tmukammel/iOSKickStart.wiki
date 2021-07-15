# Welcome to the iOSKickStart wiki!

## Conform to these protocols

### User defined runtime attributes

1. Prefix all stringKeys that are referred from some constant file with `key`
2. General attribute naming convention `itemItemProperty`
   - Ex:
     - 'backgroundColor' for UINavigationBar.backgroundColor
     - 'titleImage' for UINavigationItem.titleImage

## Development planning

- GlobalConstants interface
  - Fonts
  - Colors
  - UIStandards
    - StandardCornerRadious
- UIViewController+Extension.swift
  - Router
- UILabel+Extension.swift
  - keyFontNameAndSize (e.g: "arial,21")
