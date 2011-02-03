This transformer will remove any element that doesn't contain any other nodes or non-whitespace text.

```ruby
lambda {|env|
  node = env[:node]
  return unless node.elem?

  unless node.children.any?{|c| c.text? && c.content.strip.length > 0 || !c.text? }
    node.unlink
  end
}
```