# Guide to setting up a basic renderer

This gem requires you to have at least one component, which has within it at least one view/template pair.

```bash
src
├── components
│   ├── weather
│   │   ├── models
│   │   │   ├── daily_summary.rb
│   │   │   ├── weekly_summary.rb
│   │   ├── templates
│   │   │   ├── daily_summary.mustache
│   │   │   ├── weekly_summary.mustache
```

> daily_summary.rb

```ruby
require 'alephant/renderer/views/html'
require 'date'

class DailySummary < Alephant::Renderer::Views::Html
  def temp
    @data[:time].round 0
  end

  def time
    DateTime.now.strftime "%d/%m/%Y %H:%M"
  end

  def summary
    @data[:summary].capitalize
  end
end
```


> daily_summary.mustache

```mustache
Weather for {{ time }}
{{ summary }} - {{ temp }}°
```