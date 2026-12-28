# Roadmap

A list of possible features and how they are progressing

| Title | Description | Status | Released |
|-------|-------------|--------|----------|
| Specs | Finishing the overall palette spec file | ✅ | v1.0.0 |
| Ruby Config | Move YML to Ruby Config setup | ✅ | v1.0.0 |
| Show Export Locations | Put export locations in terminal returns | ✅ | v1.0.5 |
| '$colour' References | Point one config colour at another with `$name`, with circular reference detection | ✅ | v1.0.5 |
| Relative Light and Dark | Make `-light` lighter and `-dark` darker than the base colour; they are currently swapped | 📋 |  |
| Output Order | Sort absolutes numerically so `-50` comes before `-100` | 📋 |  |
| Validations | Minimum of checking the type of value passed; fix the output files warning that always shows | 📋 |  |
| '$blank' Function | Finish the '$blank' copy functionality to provide colour names | 📋 |  |
| Viewing Colours | Have a view that can be copied to apps to allow users the ability to quickly review the colours generated | 🚧 |  |
| View Uses | Make a page/partial/component that can be used to view the colour outputs | 🚧 |  |
| Output Options | Allow output colour variables to the terminal | 📋 |  |
| Generators | Migrate off the reliance of Rails Generators | 🔍 |  |
| Colour Methods | Different colour model and space methods for adapting colours, and the steps to go with them | 🔍 |  |
| Default Colours | Add more defaults such as different Tailwind version colours. Could pull from ColorSwatchCollection | 🔍 |  |
| Hex Round Trip | Keep a base hex unchanged in its own absolute step (`#2cb1bc` currently returns `#2bb1bc`) | 🔍 |  |

## Extra Information

- View Uses
  - first step is putting raw html in a file that can be copied and used
  - second step is to make a page that can be added to routes
  - further development of this would be to show accessibilty ratings and more in-depth information of the palettes

## Status Legend

- 🔍 **Research** - Investigating feasibility and requirements
- 📋 **Planned** - Scheduled for future development
- 🚧 **In Progress** - Currently being developed
- ✅ **Complete** - Feature is finished and released
- ⏸️ **On Hold** - Temporarily paused
- ❌ **Cancelled** - Decided not to implement
