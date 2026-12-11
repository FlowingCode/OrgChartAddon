[![Published on Vaadin Directory](https://img.shields.io/badge/Vaadin%20Directory-published-00b4f0.svg)](https://vaadin.com/directory/component/orgchart-add-on)
[![Stars on vaadin.com/directory](https://img.shields.io/vaadin-directory/star/orgchart-add-on.svg)](https://vaadin.com/directory/component/orgchart-add-on)
[![Build Status](https://github.com/FlowingCode/OrgChartAddon/actions/workflows/maven.yml/badge.svg)](https://github.com/FlowingCode/OrgChartAddon/actions/workflows/maven.yml)
[![Vaadin Directory](https://img.shields.io/vaadin-directory/v/orgchart-add-on)](https://vaadin.com/directory/component/orgchart-add-on)
[![Javadoc](https://img.shields.io/badge/javadoc-00b4f0)](https://javadoc.flowingcode.com/artifact/com.flowingcode.vaadin.addons/orgchart-addon)

# OrgChart Add-On

OrgChart Add-On is a Vaadin 14+ NPM mode integration of the library [OrgChart](https://github.com/dabeng/OrgChart).

## Features

* Displays an organization chart from a tree of items
* Configurable node title and content, chart direction, depth and vertical depth
* Pan and zoom, with zoom in and zoom out limits
* Expand and collapse nodes (can be disabled), and toggle siblings
* Hybrid nodes, whose descendants are arranged vertically
* Custom node templates, with access to custom item properties
* Node styling with CSS class names
* Chart title
* Export to PNG or PDF, with a configurable file name
* Drag and drop of nodes, with a listener notified when a node is moved
* Node click listener
* Chart edition: add children, siblings or a parent, update and remove nodes, with a listener for each change

## Supported versions

Supported versions: Vaadin 14-25 (add-on version 5.x)

## Online demo

[Online demo here](https://addonsv25.flowingcode.com/orgchart)

## Download release

[Available in Vaadin Directory](https://vaadin.com/directory/component/orgchart-add-on)

### Maven install

Add the following dependencies in your pom.xml file:

```xml
<dependency>
   <groupId>com.flowingcode.vaadin.addons</groupId>
   <artifactId>orgchart-addon</artifactId>
   <version>X.Y.Z</version>
</dependency>
```
<!-- the above dependency should be updated with latest released version information -->

```xml
<repository>
   <id>vaadin-addons</id>
   <url>https://maven.vaadin.com/vaadin-addons</url>
</repository>
```

SNAPSHOT versions are published to [GitHub Packages](https://github.com/FlowingCode/OrgChartAddon/packages) (`https://maven.pkg.github.com/FlowingCode/OrgChartAddon`), which requires authenticating with a GitHub token that has the `read:packages` scope.

## Building and running demo

- git clone repository
- mvn clean install jetty:run

To see the demo, navigate to http://localhost:8080/

## Release notes

See [here](https://github.com/FlowingCode/OrgChartAddon/releases)

## Issue tracking

The issues for this add-on are tracked on its github.com page. All bug reports and feature requests are appreciated. 

## Contributions

Contributions are welcome. There are two primary ways you can contribute: by reporting issues or by submitting code changes through pull requests. To ensure a smooth and effective process for everyone, please follow the guidelines below for the type of contribution you are making.

#### 1. Reporting Bugs and Requesting Features

Creating an issue is a highly valuable contribution. If you've found a bug or have an idea for a new feature, this is the place to start.

* Before creating an issue, please check the existing issues to see if your topic is already being discussed.
* If not, create a new issue, choosing the right option: "Bug Report" or "Feature Request". Try to keep the scope minimal but as detailed as possible.

> **A Note on Bug Reports**
> 
> Please complete all the requested fields to the best of your ability. Each piece of information, like the environment versions and a clear description, helps us understand the context of the issue.
> 
> While all details are important, the **[minimal, reproducible example](https://stackoverflow.com/help/minimal-reproducible-example)** is the most critical part of your report. It's essential because it removes ambiguity and allows our team to observe the problem firsthand, exactly as you are experiencing it.

#### 2. Contributing Code via Pull Requests

As a first step, please refer to our [Development Conventions](https://github.com/FlowingCode/DevelopmentConventions) page to find information about Conventional Commits & Code Style requirements.

Then, follow these steps for creating a contribution:
 
- Fork this project.
- Create an issue to this project about the contribution (bug or feature) if there is no such issue about it already. Try to keep the scope minimal.
- Develop and test the fix or functionality carefully. Only include minimum amount of code needed to fix the issue.
- For commit message, use [Conventional Commits](https://github.com/FlowingCode/DevelopmentConventions/blob/main/conventional-commits.md) to describe your change.
- Send a pull request for the original project.
- Comment on the original issue that you have implemented a fix for it.

## License & Author

This add-on is distributed under Apache License 2.0. For license terms, see LICENSE.txt.

OrgChart Add-On is written by Flowing Code S.A.

Hybrid Demo uses [People icons created by Creartive - Flaticon](https://www.flaticon.com/free-icons/people)

# Developer Guide

## Getting started

Here is a simple example on how to try out the add-on component:

```java
OrgChartItem item1 = new OrgChartItem(1, "Root item", "Root Level");
OrgChartItem item2 = new OrgChartItem(2, "Item 2", "Level 1");
OrgChartItem item3 = new OrgChartItem(3, "Item 3", "Level 1");
item1.setChildren(Arrays.asList(item2, item3));

OrgChart orgChart = new OrgChart(item1);
orgChart.setChartTitle("A Title");
orgChart.setChartNodeContent("title");
orgChart.setChartExportButton(true);
orgChart.setChartZoom(true);
orgChart.setChartDraggable(true);

// add to a layout
VerticalLayout layout = new VerticalLayout();
layout.add(orgChart);
```

## Special configuration when using Spring

By default, Vaadin Flow only includes `com/vaadin/flow/component` to be always scanned for UI components and views. For this reason, the add-on might need to be allowed in order to display correctly. 

To do so, just add `com.flowingcode` to the `vaadin.allowed-packages` property in `src/main/resources/application.properties`, like:

```
vaadin.allowed-packages = com.vaadin,org.vaadin,dev.hilla,com.flowingcode
```
 
More information on Spring scanning configuration [here](https://vaadin.com/docs/latest/integrations/spring/configuration/#configure-the-scanning-of-packages).
