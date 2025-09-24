Ephemeral state is a local state where it is only contained in a singkle widget and cannot persist beyond the lifecycle of the widget. While the App state is accessible and potentially shared across
multiple widgets, pages, or even the entire application, it can also persist persist across user sessions or to be easily restored. This might involve storing data in 
local storage, databases, or retrieving it from a backend server. 

This makes app state particularly useful for handling features like user authentication (where login state must be shared across pages), shopping carts (where data persists between screens), 
and global settings (like themes or language).

This clearly tells that app state is better, but app state still have some advantages and disadvantages.
Advantages:
- Simplified Data Sharing: Makes it easy to share state across widgets without messy prop drilling.
- Scalability: Handles growth and complexity better as the app expands.
- Maintainability: Separates business logic from UI, leading to cleaner, modular, and testable code.

Disadvantages:
- Complexity & Boilerplate: Advanced patterns (Bloc, Redux) can be heavy for small projects.
- Unnecessary Rebuilds: Poor implementation may cause excessive widget rebuilds in large trees.
- Learning Curve: Each solution (Provider, Riverpod, Bloc, etc.) has unique concepts that take time to master.
