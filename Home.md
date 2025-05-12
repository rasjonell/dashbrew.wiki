# Welcome to the Dashbrew Wiki

Dashbrew is a highly customizable terminal dashboard application that allows you to create beautiful, interactive terminal-based dashboards. With Dashbrew, you can monitor systems, track tasks, visualize data, and more - all from your terminal.

![Dashbrew Screenshot](https://github.com/rasjonell/dashbrew/raw/master/screen.gif)

## About Dashbrew

Dashbrew is built with Go and uses the Charm libraries (Bubble Tea, Lip Gloss) to create rich terminal user interfaces. It's designed to be:

* Modular: Mix and match different component types
* Flexible: Create custom layouts with containers
* Data-driven: Connect to APIs, scripts, or files
* Responsive: Adjusts to terminal size
* Interactive: Navigate between components, refresh data, and more

## Wiki Navigation

- [**Layout System**](https://github.com/rasjonell/dashbrew/wiki/Layout-System)
  - [Common Layout Patterns](https://github.com/rasjonell/dashbrew/wiki/Layout-System#common-layout-patterns)
  - [Tips for effective layouts](https://github.com/rasjonell/dashbrew/wiki/Layout-System#tips-for-effective-layouts)
- [**Components**](https://github.com/rasjonell/dashbrew/wiki/Components)
  - [Text Component](https://github.com/rasjonell/dashbrew/wiki/Components#text-component)
  - [List Component](https://github.com/rasjonell/dashbrew/wiki/Components#list-component)
  - [Todo Component](https://github.com/rasjonell/dashbrew/wiki/Components#todo-component)
  - [Chart Component](https://github.com/rasjonell/dashbrew/wiki/Components#chart-component)
  - [Table Component](https://github.com/rasjonell/dashbrew/wiki/Components#table-component)
  - [Histogram Component](https://github.com/rasjonell/dashbrew/wiki/Components#histogram-component)
- [**Configuration**]()
- [**Usage**]()
  - [Command Line Options]()
  - [Tips and Tricks]()

## Dashboard Anatomy

A Dashbrew dashboard consists of:

1. **Components**: Individual UI elements that display data (text, lists, charts, etc.)
1. **Containers**: Layout elements that organize components
1. **Data Sources**: Where components get their information (scripts, APIs, files)
1. **Styling**: Visual appearance settings

Each of these elements is configured in your `dashboard.json` file, which defines the entire structure and behavior of your dashboard.

## Examples

ToDo :(