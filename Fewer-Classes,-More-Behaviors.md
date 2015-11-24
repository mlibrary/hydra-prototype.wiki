In Hydra, when setting up Classes we include Modules as a way to organize common code patterns:

```ruby
class Book < ActiveFedora::Base
  include DLPS::BasicMetadata
end
```

Every instance of `Book` has any methods/properties defined in `DLPS::BasicMetadata`.

Ruby can also extend *instances* of a Class, and only that instance is extended by the Module:

```
book1 = Book.new
book1.extend DLPS::ExtraMetadata
```

---

One of the Lurking Complications is how we model data that has heretofore existed in separate repositories to live in *one* repository. We could uses namespaces (`DeepBlue::Item` and `DLPS::Item`), but that's really not any different from having explicitly named classes (`DeepBlueItem`, `DLPSItem`) and the more we dig into what happens when you put Image Class and Text Class together, the more *those* start blurring together.

And really: what does it mean for preservation in *Fedora* that a resource has a `rdf:Class` of `DeepBlueItem`?

So maybe instead of trying to define so many types of `Work`, we take the approach of mixing in behaviors --- resources would have a `umich:mixinTypes` property, analogous to the `fedora:mixinTypes` property. The repository would just have resources of class `Item` ... but based on the values in `umich:mixinTypes`, any instance of that `Item` would gain appropriate behaviors.

---

A contrived example: in Deep Blue, whether `Collection` can support embargoed items is determined at run-time. Using the approach outlined in this page, instead of adding a `supports_embargoes` property to the `Collection` class, we'd add the embargo-able behavior to particular instances:

```ruby
normal_collection = Collection.new
normal_collection.save

embargoable_collection = Collection.new
embargoable_collection.umich_mixinTypes << UMICH::Behaviors::Embargoable
```

The presence of `UMICH::Behaviors::Embargoable` in the `umich:mixinTypes` array would imply

```
embargoable_collection.extend(UMICH::Behaviors::Embargoable)
```

and now *this* collection instance supports embargoes.

