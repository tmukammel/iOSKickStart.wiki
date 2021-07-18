# Welcome to the iOSKickStart wiki!

## Conform to these protocols

### User defined runtime attributes

1. Prefix all attribute names that are referred from some constant file with `key`
2. Prefix all localization attributes with `localized`

   - Ex:
     - 'keyLocalizedTitle' for UITabBarItem.title

3. General attribute naming convention `propertyItem`
   - Ex:
     - 'keyColorBackground' for UINavigationBar.backgroundColor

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
