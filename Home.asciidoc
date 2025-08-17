= TintedThemingSwift Documentation
:toc:
:toclevels: 3
:source-highlighter: highlight.js

A Swift package for working with Base16 and Base24 color themes.

== Quick Start

[source,swift]
----
import TintedThemingSwift

let loader = TintedThemesLoader()
let themes = loader.loadBase16Themes()
----

== API Reference

=== Base16Theme

[source,swift]
----
struct Base16Theme {
    let name: String
    let author: String
    // 16 color properties...
}
----

=== Base24Theme

[source,swift]
----
struct Base24Theme {
    let name: String
    let author: String
    // 24 color properties...
}
----

== Examples

=== SwiftUI Integration

[source,swift]
----
struct ContentView: View {
    let theme = Base16Theme.default
    
    var body: some View {
        VStack {
            Text("Hello, World!")
                .foregroundColor(theme.base05.color)
                .background(theme.base00.color)
        }
    }
}
----

[NOTE]
====
This package is a Swift API implementation for the https://github.com/tinted-theming/schemes[TintedTheming/Schemes] project.
====

== Installation

=== Swift Package Manager

. Open your project in Xcode
. Go to File → Add Package Dependencies
. Enter the repository URL:
+
[source]
----
https://github.com/aspauldingcode/TintedThemingSwift.git
----

== Troubleshooting

[WARNING]
====
Ensure your deployment target meets the minimum requirements:
- iOS 15.0+
- macOS 12.0+
- watchOS 8.0+
- tvOS 15.0+
====