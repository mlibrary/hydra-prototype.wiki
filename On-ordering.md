# Ordering in RDF

As a pure graph oriented formalism, RDF offers no predefined possibility (besides the disputed Bag mechanism) to express order. In the remainder of this article we present several possibilities to express order in RDF <sup>[1](#1)</sup>.

# READ AT YOUR PERIL --- HALF BAKED THOUGHTS FOLLOW

Indirect container properties (see: `aggregates :members`) also provides an ordered property (e.g. `ordered_members`) which creates order proxies in the http://www.iana.org/assignments/link-relations/ namespace.

The ordered list of members is not automatically populated by using `obj.members << other_obj`. The ordered property has to be explicitly used: `obj.ordered_members << other_obj`.

The basic container (e.g. `Collection`) then gets an `iana:first` and `iana:last` pointing to the proxy objects in the indirect container (e.g. `members`). The proxy object gets `iana:next` and `iana:prev` as appropriate.

Of note is that this doesn't seem to discriminate between *which container* is used --- in my `Bag` model, I have both the `members` indirect container supplied by `Hydra::Works::CollectionBehavior`, and a `works` container that uses an app-defined relationship (`http://lib.umich.edu/models#hasWork`). In one bag (`bag`), I set `ordered_works`. Now, while `bag.members` returns a different list from `bag.works`, `bag.ordered_members` and `bag.ordered_works` return the same list (the items in `bag.works`).

This implies that a `pcdm:Object` can only support *one* ordered relationship. (RDF has always been lousy with ordered sequences, so I don't know how much this matters.)

----

<a name="#1" href="http://infolab.stanford.edu/~stefan/daml/order.html">Representing Order in RDF</a>
