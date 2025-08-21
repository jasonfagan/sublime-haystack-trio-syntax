# Haystack Trio Syntax Highlighting for Sublime Text

A comprehensive syntax highlighter for [Project Haystack Trio](https://project-haystack.org/doc/docHaystack/Trio) files in Sublime Text. Trio is a simple plain text format used for hand authoring Haystack data, commonly used in SkySpark and other IoT/building automation systems.

## Features

- **Complete Trio syntax support** based on the official Project Haystack specification
- **All Haystack data types**: strings, numbers with units, references, dates, coordinates, lists, dicts, and more
- **Multi-line content support**: Zinc blocks, Trio blocks, and nested lists
- **Embedded Axon code highlighting** in `src:` blocks for SkySpark function definitions
- **Entity separation** with dash lines
- **Comments** and proper tag formatting
- **Smart string handling** for both quoted and unquoted safe strings

## Screenshots

### Basic Trio Syntax
```trio
// Building entity
id: @building1
dis: "Main Office Building"
site
area: 50000ft²
geoAddr: "123 Main St, New York, NY"
geoCoord: C(40.7589,-73.9851)
tz: "New_York"
```

### Embedded Axon Code
```trio
id: @readSitePoints
dis: "Read All Site Points"
func
src:
  (siteRef) => do
    // Get all points for the site
    points: readAll(point and siteRef==siteRef)
    
    // Filter and return displayable info
    points.map(p => {
      id: p->id,
      dis: p->dis,
      kind: p->kind,
      unit: p->unit
    }).sort("dis")
  end
```

## Installation

### Method 1: Manual Installation

1. Download the `Trio.sublime-syntax` file
2. Open Sublime Text
3. Go to `Preferences` → `Browse Packages...`
4. Navigate to the `User` folder
5. Copy `Trio.sublime-syntax` into the `User` folder

### Method 2: Package Control

This package will be available through Package Control. Once published:

1. Open Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`)
2. Type "Package Control: Install Package"
3. Search for "Trio Syntax"
4. Install

### Setting File Association

After installation, Trio syntax will automatically be applied to `.trio` files. To manually set the syntax:

1. Open a Trio file
2. Go to `View` → `Syntax` → `Trio`
3. Or use Command Palette: "Set Syntax: Trio"

## Supported File Extensions

- `.trio` - Primary Trio format files

## Syntax Features

### Data Types
- **Strings**: `"quoted strings"` and `unquoted_safe_strings`
- **Numbers**: `42`, `3.14`, `72°F`, `1000ft²`
- **References**: `@site1.ahu.zoneTemp`
- **Dates/Times**: `2023-12-25`, `14:30:00`, `2023-12-25T14:30:00-05:00 New_York`
- **Coordinates**: `C(40.7589,-73.9851)`
- **Lists**: `[1, 2, 3]`
- **Dictionaries**: `{dis:"Name", area:1000ft²}`
- **URIs**: `` `http://example.com` ``
- **Binary**: `Bin(image/png:base64data)`
- **XStr**: `Color("red")`

### Special Features
- **Entity separators**: Lines with dashes (`---`, `----`, etc.)
- **Markers**: Tags without values (implicit marker type)
- **Multi-line strings**: Indented content after tag colon
- **Nested data**: `Zinc:` and `Trio:` prefixed blocks
- **Multi-line lists**: Starting with `[` on tag line

### Axon Integration
Special support for SkySpark Axon code in `src:` blocks:
- **Keywords**: `def`, `end`, `if`, `else`, `do`, `try`, `catch`
- **Operators**: `->`, `<-`, `==`, `!=`, `?:`, `?.`
- **Built-in functions**: `read`, `readAll`, `hisRead`, `now`, `today`, etc.
- **Comments**: Both `//` line and `/* */` block comments

## Example Files

### Simple Entity Definition
```trio
id: @sensor1
dis: "Temperature Sensor"
point
sensor
his
kind: "Number"
unit: "°F"
siteRef: @building1
equipRef: @ahu1
```

### Function with Axon Code
```trio
id: @calcAverage
dis: "Calculate Average"
func
src:
  (points, span) => do
    // Read history for all points
    data: points.map(p => hisRead(p, span))
    
    // Calculate averages
    data.map(d => d.hisVals.avg).avg
  end
```

### Multi-line and Nested Content
```trio
id: @complex
dis: "Complex Example"
summary:
  This is a multi-line string
  that spans several lines
  with proper indentation

data: Zinc:
  ver:"3.0"
  id,dis,area
  @r1,"Room 1",100ft²
  @r2,"Room 2",150ft²

children: [
  {id:@child1, dis:"Child 1"},
  {id:@child2, dis:"Child 2"}
]
```

## Project Haystack Compatibility

This syntax highlighter is built according to the official [Project Haystack Trio specification](https://project-haystack.org/doc/docHaystack/Trio) and supports:

- Haystack 4.x data types and syntax
- SkySpark-specific extensions (Axon code blocks)
- Full Unicode support
- Proper escape sequence handling
- All collection types (lists, dicts, grids)

## Contributing

Found a bug or want to contribute? 

1. **Report issues**: Open an issue with example Trio code that doesn't highlight correctly
2. **Submit improvements**: Fork the repository and submit a pull request
3. **Test cases**: Help by providing more example Trio files for testing

## Related Projects

- [Project Haystack](https://project-haystack.org/) - The official Haystack project
- [SkySpark](https://skyfoundry.com/) - Analytics platform using Trio format

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Changelog

### v1.0.0
- Initial release with complete Trio syntax support
- Embedded Axon code highlighting
- All Haystack data types
- Multi-line content support
- Project Haystack specification compliance