
This page contains some preliminary thinking on where we might go with Aleph after the current 2.2 series has stabilised. It's not a set plan and would benefit from feedback. If we do it, I would very much like to make the proposed changes incrementally over a series of 2.x releases, rather than in one big 3.0 bundle. 

The basic idea is: let's **go all in on the followthemoney graph**. The current dichotomy of documents and entities is already dissolving, but issues like [#457](https://github.com/alephdata/aleph/issues/457) and the difficulty of generating RDF from documents are symptomatic for the remaining friction.

In parallel to this, we can adopt a notion of sets of arbitrary entities as a domain object. This is a possible solution to [#468 (Bookmarking)](https://github.com/alephdata/aleph/issues/468) and to a revamp of the Xref system (cf. #503).

Finally, we want to provide a set of operations to generate sets - for example cross-ref, search or filtering on a property value.

Here's some proposed tasks for part one, going all in on the followthemoney model: 

* Move the entity extractor to run against entities, not documents. The current ``document_tag`` table would become an ``entity_tag`` table with the following columns: ``entity_id``, ``collection_id``, ``origin``, ``score``, ``property``, ``value``, ``inference``. Entries in ``document_tag`` could be back-ported into this. This essentially makes entity extraction into a form of inference on entities, i.e. the tagged entities become inferred properties of the document. This means we retain the inherent uncertainty of an extracted tag in our graph representation of the document.

* Likewise, cross-referencing/matching is a process of inferring ``sameAs`` properties of ``Things``. The results from xref_item could be stored to the same table, ``entity_tag``. It thus starts to become the central store of uncertain/inferred knowledge in Aleph. 

* Once this is done, there's some housekeeping: we might want to move the contents of the ``document`` table to ``entity``, and possibly even add the contents of ``document_record`` on top of it, too (the individual pages or rows of a document would thus become entities in their own right, linked via normal entity relationships to their parent document. This would require a work-around to make sure that the text of these child records would be indexed into the main entity. The upside here is that the Aleph API becomes really lean (we're throwing away the /documents and /documents/X/records APIs), but there's a risk of overloading the entity concept too much.

Second, regarding sets: 

* The most basic use case for a set is this: As a researcher, I want to save the results of a query somehow and go through all the results, throw out the useless ones and share the result with my colleagues. The same requirement - to go through a bunch of results and throw out the bad ones, maybe mark the good ones - exists for cross-referencing. In order to not end up having to make 17 different user interaction points for this, the idea is to make one over-arching metaphor: a Result Set. 

* A set would be created e.g. by taking a query result on the search screen and pressing a "save to case file" button on top of the list. Once pressed, the query itself is turned into an entity (!) in your case file so that users in the case can see it. Attached to it would be the set of results, which now have little check marks to mark them "good" or "bad". Possible data structure: ``Set`` (``case_id``, ``entity_id``, ``origin_operation``), with ``n`` children as ``SetItem`` (``set_id``, ``entity_id`` - possibly ``type`` and ``value`` - will explain in ticket, ``score``, ``judgement``).

* It seems to me that cross-ref results can be expressed in the same structure, but that deserves further thought. Would they be turned into sets by entity, by collection, by pair of collections (like now)?

* A set could also be filtered or expanded into a child set. Imagine a set that contains 1000 companies, a filter might be to select only the BVI companies. An expansion might be to show all of their directors (or all directors linked to more than one company). Similarly, a bundle of documents could be expanded into all the names of people, or phone numbers, mentioned across them.
