The notion of an investigation workbench is about turning ``aleph`` from a **data search tool** into an **investigation management tool**. The underlying idea is that it is not enough for ``aleph`` to make external data searchable, it must also allow reporters to create workspaces where they can **create, manage and share the key elements of their own investigations**. While this obviously represents an extension in the scope of the package, it also represents a unique value proposition in comparison to the [[Alternatives]].

## Status quo

At the moment, the way investigative reporters manage the working state of their investigations is chaotic at best: a wild mix of notes, spreadsheets, folder structures, bulletin boards and email threads is used, but a real model of the investigation usually only exists in the head of the lead reporters.

This also calls into question the value of data search: reporters will submit a few key search terms and maybe store some of the results to a folder, but systematic searches of all involved parties, and an equally systematic analysis of the results is virtually non-existent. Data search tools therefore cannot be effective because they neither know all the important queries, nor do their outputs lead into a coherent model of the investigation.

## Atoms

The information produced in OCCRP's investigations typically can be grouped into the following fundamental types, their atoms:

* Companies and People of interest to the investigation
* Documents, Spreadsheets or Links to online materials
* Notes about events or reporting hypotheses

This model is obviously limited. For example, it does not very well capture information such as flight tracking data, social media intelligence, or bank transactions.

These atoms are connected via secondary information, such as name matches of persons in documents, matching phone, email or postal addresses, or formal relations of family connection, company ownership, etc.

The workbench should make it trivial for reporters to create instances of each of these atoms, connect them in meaningful ways (both manually and through machine-extracted links), and to share them with their colleagues.

* See also [[Investigation Workbench]]

## Recommendation, not search

Given an investigative context composed of such atoms, the fundamental task of ``aleph`` transforms from data *search* (i.e. responding to explicit user requests) to *recommendation* (i.e. completing an investigation context with external information).

Knowing, for example, that an investigation includes two individuals makes it obvious to suggest that it should also include a company in which they both are directors.

* See also [[Lead Generation]]