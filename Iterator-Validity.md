While CTL containers share similar iterator validity rule (eg. with `foreach`) to that of STL for its various containers, CTL iterators are best used with one rule in mind:

1. Elements must not be added, removed, or sorted, to or on a container while iteration is being performed on the container.