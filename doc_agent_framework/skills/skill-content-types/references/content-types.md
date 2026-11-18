# Content Types Reference

This file has one entry for each content type. The Module TOC has its
entry in `module-toc-standard.md`. Each entry gives the purpose, the
readers, the required contents, the boundaries to other types, the page
file name, and the definition of done.

The entries come from the instruction comments of the templates in
`../templates/`. When you change an entry, change its template too. The
checklist in each template uses the same words as the definition of done
here.

`module-toc-standard.md` describes how the types form one topic tree for
each module. `template-usage.md` describes how an agent copies and fills
a template.

Other skills own the QDoc rules that are the same for all types: line
wrapping, output file names, TOC attachment, alt text, and the style of
`\brief`. This file does not repeat them.

## Content Type Overview

| Content type | Template | Page file name |
|---|---|---|
| Module overview | templates/module-overview.qdoc | `<module>-index.html` |
| Getting started guide | templates/getting-started.qdoc | `<module>-getting-started.html` |
| Development environment setup | templates/environment-setup.qdoc | `<platform>-requirements.html` |
| Tutorial | templates/tutorial.qdoc | `<module>-tutorial-<name>.html` |
| How-to guide | templates/how-to.qdoc | `<module>-how-to-<task>.html` |
| Conceptual article | templates/conceptual-article.qdoc | `<module>-<topic>.html` |
| Best practices and performance guide | templates/best-practices.qdoc | `<module>-best-practices-<topic>.html` |
| CMake command reference | templates/cmake-command-reference.qdoc | `qt-<command>.html` |
| Command-line (CLI) tool reference | templates/cli-tool-reference.qdoc | `<module>-tooling-<toolname>.html` |
| Migration guide | templates/migration-guide.qdoc | `<newmodule>-migration-guide.html` |
| Known limitations | templates/known-limitations.qdoc | `<module>-known-limitations.html` |
| Example documentation | templates/example-documentation.qdoc (skeleton) | QDoc makes the name from `\example` |
| Module TOC | templates/module-toc.qdoc | `<module>-toc.html` |

---

## Module Overview

**Template:** templates/module-overview.qdoc

**Page:** `<module>-index.html`, the landing page of the module.

**Purpose:** The module overview is the first page that a reader sees. It
is also the page that matters most for sales. On this page, an evaluator
decides whether the module solves their problem and whether the rest of
the documentation is worth reading. The page names the problem that the
module solves, not the technology. It sends each kind of reader to their
next step.

**Audience:** Evaluators first. All other readers also pass through this
page. A new user must see where to start on the first screen. An
experienced developer must reach the API reference in one click.

**Contents:**

1. The evaluator opening: 200 to 300 words of text before the first
   heading. It answers five questions:
   - Which problem does the module solve?
   - Who is the module for, and when do they use it?
   - What does a typical application with the module look like: which
     parts does it have, and how do they work together?
   - What are the trade-offs, the limitations, and the platform limits?
   - When does the reader use this module and not a similar Qt module?
2. What the reader needs to use the module in a project: the QML import
   statement and the CMake lines that link the C++ library.
3. A short code example that shows what code with the module looks like.
   It shows the API. It is not a starting point for copying, so it does
   not need to compile on its own.
4. Links for each kind of reader: getting started, how-to guides, concepts
   and best practices, and reference and examples.
5. "Platform Support and Dependencies", with a table of the limits on each
   platform.
6. A "Limitations" section, only if the module has limitations. It lists
   the three to five limitations that matter most when readers decide
   whether to use the module. Each one is one sentence and a fact that the
   reader can check: a number with its conditions, or what is not
   supported. If the module has a Known limitations page, the section
   links to it for the full list. The opening names the most important
   limitation, and this section lists all the important ones. A module
   without limitations has no such section.
7. "Module Status and Licensing": the Qt version that introduced the
   module, the Technology Preview or deprecation status in a clear place,
   and the license terms.

**Recommended:** If the module has visual components, show a screenshot
directly after the evaluator opening, on the first screen. Qt Quick,
Qt Quick Controls, Qt Charts, Qt Graphs, and Qt Quick 3D are examples of
such modules. An evaluator decides faster from a picture of what the
module draws than from a description. Show a realistic screen with the
main components of the module and realistic data. Do not show one
control on an empty background. Follow QUIP 21 for the image format and
the alt text. A module that draws nothing, such as Qt Network or Qt SQL,
has no screenshot.

**Boundaries:** The page is not a list of features and does not describe
the API. Its links are the same as the links on the TOC page of the
module.

**Definition of done:**

- [ ] The opening names a problem, not a list of APIs
- [ ] A new user sees where to start on the first screen
- [ ] An experienced developer reaches the reference in one click
- [ ] The page states the platform limits and the trade-offs, including
      what is missing
- [ ] If the module has limitations, a "Limitations" section lists the
      most important ones as facts that the reader can check, and links
      to the Known limitations page if there is one
- [ ] The Technology Preview or deprecation status is easy to see
- [ ] For a module with visual components, a screenshot of a realistic
      screen follows the opening

---

## Getting Started Guide

**Template:** templates/getting-started.qdoc

**Page:** `<module>-getting-started.html`, the first of the learning
topics of the module.

**Purpose:** A first working result in less than 30 minutes. A new user
who reaches that result quickly usually stays with the module. So the
page must make the result fast and certain.

**Audience:** New users of the module. They give up faster than any other
readers, and they are the only readers who do not have a project yet.

**No forks:** The guide chooses one setup for the reader and uses it from
start to end: one platform, one IDE or editor, and one build system. It
chooses the combination that most readers of the module use. It never
says "if you use CMake, do X; otherwise, do Y". It offers no
alternatives and covers no edge cases. A guide that branches is the most
common reason why a getting-started page fails.

**Contents:**

1. One sentence that names the working result that the reader builds,
   and the time that it takes, at most 30 minutes.
2. A short "What You Need" list: Qt with the module, the chosen IDE or
   editor, and at most one more item. The guide does not describe how to
   set up a platform. It links to the development environment setup page
   instead.
3. Numbered steps. The reader can paste each step as it is. Each step has
   one action and one result that the reader can see. The code is
   complete, with all includes and imports. Test the whole guide on a
   clean machine before you publish. If the module builds something
   visual, such as QML controls or widgets, add a screenshot to each step
   where it helps the reader to compare the result with their screen.
4. A running result at the end that the reader can see, with a
   screenshot.
5. A "What's Next" section that links to the tutorial series, the how-to
   guides, and the module overview.

**Boundaries:** A getting-started guide is not a tutorial, because it
does not explain why. It is not a how-to, because it does not describe a
task in an existing project. It is not a platform setup guide: it links
to the environment setup page as a prerequisite.

**Definition of done:**

- [ ] One sentence says what the reader builds
- [ ] The page says how long it takes, at most 30 minutes
- [ ] The prerequisites are few: Qt, one named IDE or editor, and at
      most one more item
- [ ] The steps are numbered and never branch
- [ ] Each step with a visible result has a screenshot of that result
- [ ] The page ends with a working result that the reader can see and
      run
- [ ] The page links to a tutorial for more depth

---

## Development Environment Setup

**Template:** templates/environment-setup.qdoc

**Page:** `<platform>-requirements.html`, like the Boot to Qt
"Requirements for {OS}" pages. These pages are in qtdoc. The
getting-started guide of a module links to them as a prerequisite. They
are not entries on the TOC page of a module. Make one page for each host
operating system (`<platform>-requirements-<hostos>.html`) only when one
page is too long to read quickly.

A page called `<platform>-getting-started.html` that sets up a toolchain
and does not build a first application has the name of a getting-started
guide and the content of an environment setup page. Report it as
non-conforming.

**Purpose:** The page covers everything between "Qt is installed" and "I
can build, run, and debug for this platform": the tools and their
versions, the SDK and toolchain, environment variables, the device or
emulator, and the problems of each host operating system. This is the
page where the instructions differ for each operating system. A
getting-started guide must not do that, so it links to this page instead
of repeating it.

**Audience:** Developers who build for a platform for the first time, and
developers who check their setup after they update Qt or an SDK.

**Contents:**

1. A list of prerequisites that says what each component is for, for
   example "NDK: for building C++ code". Readers can then skip what they
   already have.
2. The installation through a tool first, such as the Qt Online
   Installer or the setup wizard of Qt Creator. The manual installation
   comes after it.
3. A "Using an Existing Setup" section: how to set the tools to an SDK or
   toolchain that is already installed, with the usual installation paths
   for each operating system.
4. The exact versions that were tested, tied to the Qt release, for
   example "Qt X.Y uses NDK Z". All versions are in one compatibility
   table. A new release then changes one table and not many paragraphs.
5. Environment variables with a real example value for each host
   operating system, and install commands for each operating system under
   "For example on {OS}:". There is no single instruction for all
   operating systems.
6. The problems of each host operating system in their own subsections,
   for example drivers, path length limits, extra packages, or hardware
   acceleration.
7. A "Testing the Setup" section at the end: a command or an example to
   run, and the result that shows that the setup works.
8. "Next Steps", linking to the getting-started guide.

**Boundaries:** The page has no steps for building an application. Those
steps belong in the getting-started guide that links to this page.

**Definition of done:**

- [ ] Each component says what it is for
- [ ] The page gives the exact tested versions for a Qt release
- [ ] The installation through a tool comes before the manual
      installation
- [ ] The page says how to use an SDK or a toolchain that is already
      installed
- [ ] Environment variables have example values for each operating
      system
- [ ] The problems of each host operating system have their own
      subsections
- [ ] The page ends with "Testing the Setup" and the expected result
- [ ] The getting-started guide links to the page as a prerequisite, and
      the page has no steps for building an application

---

## Tutorial

**Template:** templates/tutorial.qdoc

**Page:** `<module>-tutorial-<name>.html`.

**Purpose:** A tutorial teaches the module. The reader builds something
real from start to end, and the tutorial explains why as well as how. A
new user does not have a project yet, and the tutorial gives them one.

**Audience:** New users who learn the module. They learn before they
work, so the tutorial expects no practical knowledge beyond the
prerequisites that it states.

**Contents:**

1. The learning outcome ("After completing this tutorial, you will be
   able to..."), with objectives that start with a verb.
2. A realistic product, shown in an image at the start, and a time of
   15 to 60 minutes.
3. A "Before You Begin" section: the readers, what they must know, and
   the tools or files that they need.
4. An optional background section. It links to the conceptual article
   and does not explain the concept in detail.
5. Steps. Each step first says why it is needed, then gives the action,
   the complete working code with all includes and imports, and the
   result to check before the next step. Each step builds on the previous
   one. If the tutorial builds something visual, such as QML controls or
   widgets, add a screenshot to each step where it helps the reader to
   compare the result with their screen.
6. One path that always succeeds. The tutorial leaves out everything that
   can go wrong. Error handling belongs in how-tos and troubleshooting
   pages.
7. A summary of the skills that the reader practiced, and next steps that
   link to more tutorials, how-tos, and concepts.

If the material takes more than about 60 minutes, split it into a series
of chapters. Each chapter has its own page and ends with a working result
that the reader can see. An index page for the series states the learning
outcome of the whole series and lists the chapters in order.

**Boundaries:** A tutorial is not a how-to. If the reader needs only the
steps for one task, write a how-to.

**Definition of done:**

- [ ] The page states the learning outcome: "After completing this
      tutorial, you will be able to..."
- [ ] The reader builds a realistic product
- [ ] The page explains why as well as how
- [ ] Each step builds on the previous one
- [ ] Each step with a visible result has a screenshot of that result
- [ ] Each code sample has all its import and include statements

---

## How-To Guide

**Template:** templates/how-to.qdoc

**Page:** `<module>-how-to-<task>.html`, like the `creator-how-to-*.html`
pages of the Qt Creator documentation. Each how-to belongs to the how-to
group of the module, so that it appears on the group page. Each module
has one group page.

**Purpose:** A how-to helps the reader to do one task in an existing
project, in the recommended way. Developers come with a task much more
often than with a question about theory. Pages about tasks are what the
documentation needs most.

**Audience:** Developers who have a project, know the module in practice,
and need to do one task now.

**Contents:**

1. A title that names a task ("How to ..."), not an API, and one sentence
   that says what the reader achieves.
2. A "Before You Begin" list: what the reader must know, the module with
   its CMake line if one line is enough, and any files or devices.
3. Numbered steps, at most 8 to 10. Split a bigger task into several
   how-tos. Each step starts with an imperative verb, not an -ing form.
   Each step has one action and working code, and names the result that
   the reader can see when possible.
4. The goal before the instruction, in every step and paragraph
   (Phase 1 R65, not yet codified here). The text first says what
   readers want to achieve, then which API does it, then how to set the
   API and what happens. Name the member (`\l Type::member`) instead
   of a pronoun such as "its" or "it" (G7). For example, do not write "Scroll the page
   instead of the window. `\l ScrollView` adds scroll bars to a
   `\l Flickable`. Bind its `\c contentWidth` to `\c availableWidth` so
   the content uses the view's width." Write "To scroll a view instead of
   the entire window, use `\l ScrollView` as the view container.
   `\l ScrollView` adds scroll bars to a `\l Flickable`. To avoid
   horizontal scrolling, set `\l ScrollView::contentWidth` to
   `\c availableWidth`, so that the content uses the view's width."
5. A sentence at the end: what the reader has now, and how to check it.
6. A "Common Errors" table with the symptom, the cause, and the fix.
7. See-also links to related how-tos, the conceptual article, and the
   main class reference.

A how-to has 400 to 600 words, not counting code. It covers one task. If
the reader needs only one part of the page, split the page. Describe one
way to do the task, and mention other ways only as a link, if at all.
Link to concepts and do not explain them. Every code sample compiles with
the current release.

**Boundaries:** A how-to does not explain concepts: it links to the
conceptual article. It does not teach from the beginning: that is the job
of the getting-started guide or a tutorial. It covers one task in the
recommended way, and other ways are at most a link.

**Definition of done:**

- [ ] The title names a task ("How to..."), not an API
- [ ] One sentence says what the reader achieves
- [ ] The prerequisites come before the first step
- [ ] The steps are numbered, and each step has one action and working
      code
- [ ] Each step starts with an imperative verb, not an -ing form
- [ ] Each step and each instruction states the goal first, then the API
      and the setting: "To {goal}, set …, so that …" (Phase 1 R65)
- [ ] Members are named and linked (`\l Type::member`), not called "its"
      or "it" (G7)
- [ ] A "Common Errors" section gives the symptom, the cause, and the fix
- [ ] The page explains no concepts beyond what the steps need

---

## Conceptual Article

**Template:** templates/conceptual-article.qdoc

**Page:** `<module>-<topic>.html`.

**Purpose:** A conceptual article helps the reader to understand a
mechanism correctly: how it works and why it was designed that way.
Concepts make how-tos and best practices easier to use. Readers usually
come to a conceptual article through a link while they work on a task.
They rarely read it before they start.

**Audience:** Developers who meet the concept during a task, through
links from how-tos and reference pages. Experienced developers and
evaluators read the section about the design.

**Contents:**

1. One concept in each article. If the text starts to explain a second
   concept, write a second article and link the two.
2. A definition at the start that a new user could quote, and one
   sentence about the place of the concept in Qt. The most important
   information comes first: a reader who stops after two paragraphs still
   understands the concept correctly.
3. The scope: what the article covers and what it does not cover, with a
   link to the page that covers the rest.
4. One diagram near the top, instead of several diagrams in different
   places.
5. A "How it works" section: the parts, how they relate to each other,
   and the lifecycle or the data flow, from the top down.
6. Code that shows the idea, next to the text that it belongs to. A
   snippet is not a project that builds, and it has no numbered task
   steps.
7. The design and its trade-offs: why Qt works this way, which other
   designs were possible, and what the advantages and disadvantages of
   this design are.
8. A comparison with similar concepts when readers often mix them up or
   have to choose between them, and links for further reading.

**Naming:** Never call the article "<Topic> Overview". Only qtdoc articles
that give a coarse overview of Qt technologies in general use "Overview".
The title is the name of the concept, for example "The Qt Object Model"
or "Signals and Slots".

**Boundaries:** A conceptual article gives no steps for a task: that is a
how-to. It does not describe the whole API: that is the reference
documentation.

**Definition of done:**

- [ ] The article opens with a definition that a new user can quote
- [ ] The article says what it covers and what it does not cover
- [ ] The article explains how the mechanism works and why it was
      designed that way
- [ ] The article shows how the concept relates to similar concepts
- [ ] The article has no numbered task steps

---

## Best Practices and Performance Guide

**Template:** templates/best-practices.qdoc

**Page:** `<module>-best-practices-<topic>.html`, in the `best-practices`
group, so that it appears on the Best Practice Guides page.

**Purpose:** A best practices guide tells the reader what to do, what to
avoid, and why. It covers several related design decisions. A how-to
covers one task, and a conceptual article explains a mechanism. Each
section of a best practices guide ends with a recommendation.

**Audience:** Developers who know the basics of the module and now design
real applications. Only readers who understand the mechanism can use the
recommendations.

**Contents:**

1. An introduction that states the scope and the readers, with links to
   the conceptual article and the how-to guides.
2. One section for each recommendation. The most important
   recommendation comes first. Each section has:
   - the recommendation, in one sentence that is an instruction;
   - the reason: what goes wrong without it, and why this way is better,
     with numbers when possible (memory, frame times, startup time) and
     the conditions under which the numbers are true;
   - the right code, introduced with "Do this:";
   - the wrong or slow code, introduced with "Avoid this:";
   - one sentence about cases where the recommendation does not apply,
     if there are any.
3. An optional checklist at the end that the reader can use to review
   their own code.

**Recommended:** Support a performance claim with measurements when they
exist, and state the conditions of the measurement. The reader can then
compare the claim with their own case. Without a measurement, the
recommendation still needs its reason. "This is faster" alone is not
enough.

**Boundaries:** A best practices guide is not a how-to, because it covers
several related decisions and not one task. It is not a conceptual
article, because each section ends with a recommendation. A performance
claim without its conditions does not belong in it.

**Definition of done:**

- [ ] The introduction states the scope and the readers
- [ ] Each recommendation is a specific action that starts with a verb
- [ ] Each recommendation gives its reason
- [ ] Each practice shows the right code and the wrong code
- [ ] Each performance claim states its conditions, with numbers where
      measurements exist

---

## CMake Command Reference

**Template:** templates/cmake-command-reference.qdoc

**Page:** `qt-<command>.html`, in the CMake commands group of the module.

**Purpose:** An exact and complete description of one build command. A
reference page describes. It does not teach. Advice about using the
command belongs in a how-to, and the reference page links to it.

**Audience:** Developers who look up a signature, an argument, or a
default while they work on a task. They come through search and read only
the section that they need.

**Contents:**

1. A synopsis with the full signature.
2. A short description: what the command does, what it creates or
   changes, and where it fits in the build. A conceptual article, linked
   from here, covers the details.
3. Each argument, with its name, its type or allowed values, its default
   ("If not given, defaults to ..."), what it does, and how it works
   together with other arguments.
4. The Qt version that introduced the command.
5. At least one complete, realistic example, with one sentence that says
   when you use it.
6. The errors and messages that the user can get.

**Boundaries:** The page does not teach how to work with the command. If
the reader needs the steps for a task, the page links to a how-to and
does not include the steps.

**Definition of done:**

- [ ] The synopsis shows the full signature
- [ ] Each argument has its values, its default, and what it does
- [ ] The page states the Qt version that introduced the command
- [ ] The page has at least one complete, realistic example
- [ ] The page describes the errors and messages that the user can get

---

## Command-Line (CLI) Tool Reference

**Template:** templates/cli-tool-reference.qdoc

**Page:** `<module>-tooling-<toolname>.html`, for example
`qtqml-tooling-qmllint.html`. The page is in the `<module>-tooling` group.
On the TOC page, it is nested under the tooling page of the module.

**Purpose:** An exact and complete description of one command-line tool:
what it reads, what it produces, and every option that it accepts.

**Audience:** Developers who look up an option, a default, or a message
while they work on a task, and developers who add the tool to a build.

**Contents:**

1. What the tool reads and what it produces, the module that it belongs
   to, and the Qt version that introduced it.
2. A usage line that shows how to call the tool.
3. A table of options with what each option does, its allowed values,
   and its default.
4. At least one realistic command and its result.
5. The errors, exit codes, and messages that the user can get.
6. An "Integrating with the Build" section that links to the `qt_` CMake
   command and does not repeat it.

**Boundaries:** The page does not repeat the CMake command that runs the
tool, and it does not teach how to work with the tool. It links to both.

**Definition of done:**

- [ ] A usage line shows how to call the tool
- [ ] Each option has its values, its default, and what it does
- [ ] The page states the Qt version that introduced the tool
- [ ] The page has at least one realistic command with its result
- [ ] The page describes the errors, exit codes, and messages
- [ ] The build section links to the CMake command and does not repeat
      it

---

## Migration Guide

**Template:** templates/migration-guide.qdoc

**Page:** `<newmodule>-migration-guide.html`, with the title "{New
Module} Migration from {Old Module}". If one guide for each part of the
module is needed, add a suffix, as in `qtgraphs_migration_guide_2d.html`.
This type covers the move from a deprecated or replaced module to the
module that replaces it.

Two other kinds of page are not migration guides and have no template here:
the "Changes to {Module}" page of a Qt release
(`<module>-changes-qt<N>.html`, `\ingroup changes-qt-<prev>-to-<N>`) and
the "Porting to Qt <N>" guide for a new major version
(`porting-to-qt<N>[-<topic>].html`). Both are described in
`skill-qdoc/references/stub-patterns.md`.

**Purpose:** A migration guide moves an existing application from an old
module to the module that replaces it. Every module that replaces
another module needs one.

**Audience:** Users who port an application to the new module. They come
through search or the release notes. They need to find the guide in the
same place in every module. It does not need a prominent place.

**Contents, in the order in which the reader needs them:**

1. Changes to the import statement and the build system first: the QML
   import, CMake, and qmake. The reader cannot compile anything before
   these are done.
2. All features that the new module does not have, with the release. The
   reader must know early whether a migration is possible at all. If
   support is planned, the guide says so and names the release. If a
   feature was removed on purpose, the guide names what to use instead.
3. API changes that affect all migrated code, such as theming, scoped
   enums, or ownership rules, with the reason for each change.
4. One section for each feature, with complete code before and after the
   migration, not parts of it. "With {Old Module}:" and "With
   {New Module}:" introduce the samples, so that the reader always knows
   which side they are reading. Complete samples let the reader compare
   them with their own code. Comments in the new code mark each change in
   behavior, where the reader sees it.

Each change says why, if the reason is not obvious.

**Boundaries:** A migration guide covers the move from a replaced module
to the module that replaces it. API changes of one release belong on the
"Changes to {Module}" page. The move to a new major Qt version is a
"Porting to Qt {N}" guide. The migration guide does not explain the
concepts of the new module again. It links to them.

**Definition of done:**

- [ ] The import and build changes come first
- [ ] The page lists all missing features, with the release
- [ ] Each feature section has complete code before and after the
      migration
- [ ] Comments in the new code mark each change in behavior
- [ ] Each change says why, if the reason is not obvious
- [ ] The module overview links to the page

---

## Known Limitations

**Template:** templates/known-limitations.qdoc

**Page:** `<module>-known-limitations.html`, with the title "{Qt Module
Name} Known Limitations". Only a module that has limitations has this
page, and only if the limitations do not fit into the "Limitations"
section of the module overview: more than about five, or limitations that
need more than one sentence each. A module without limitations has no
page. Never publish an empty page.

**Purpose:** The page tells an evaluator or an architect what the module
does not do, or does only up to a point, before they decide to use it. A
limitation that the reader finds after that decision costs much more
than one that they find during the evaluation. A limitation that the
documentation hides also costs the reader's trust. The page puts all
limits in one place. They are not spread over concept pages and
reference entries.

**Audience:** Evaluators and architects who decide whether to use the
module, and developers who check whether a planned feature is possible.
They come from the "Limitations" section of the module overview or
through search.

**Contents:**

1. The release that the list applies to, and what the page does not
   cover, with links: bugs with workarounds (the troubleshooting and known
   issues page) and the limits of a single platform (the platform notes).
2. One section for each limitation. The sections are in order of their
   effect on the decision to use the module, with the most important
   first. Each section states:
   - the limit, as a fact that the reader can check: an exact list of
     what is not supported, or a number and the conditions under which it
     is true ("about 50,000 rows on a 2023 laptop", not "may be slow with
     large data");
   - who reaches the limit, and when: the kind of application or the
     feature;
   - the reason in one sentence, if it helps the reader plan: the design,
     a platform, or a feature that is not implemented yet;
   - the workaround or the alternative, such as another Qt module or API,
     or a statement that there is none. If a fix is planned and public,
     the section says so and names the release. Otherwise, it says
     nothing about plans.
3. A list of simple limitations, if the module has any. A limitation that
   one or two short sentences state completely does not need its own
   section. Each list item states the fact. If there is an alternative,
   the item names it in the same sentence, for example "Printing is not
   supported. Export to PDF with {API} instead." The list comes after the
   sections, under the heading "Other Limitations". If all limitations
   are simple, the page has only the introduction and the list, without
   the heading.

**Boundaries:** A limitation belongs to the current release. The reason
is the design or a feature that is not implemented yet. A bug that will
be fixed is a known issue and belongs on the troubleshooting page. A
limit of one platform belongs on the notes page of that platform, and
this page links to it. The page is not a roadmap. It has no history
("used to"), no apologies, and no comparisons with products that are not
Qt. When a limitation is removed, delete it from the page and mention
the change on the "Changes to {Module}" page.

**Definition of done:**

- [ ] The page states the release that the list applies to
- [ ] Each limitation is a fact that the reader can check: a number with
      its conditions, or an exact list
- [ ] Each limitation in a section has a workaround or an alternative,
      or says that there is none
- [ ] The sections are in order of their effect on the decision to use
      the module
- [ ] The list holds only limitations that one or two short sentences
      state completely. A limitation that needs a reason, a condition, or
      a workaround with steps has a section
- [ ] The page has no known issues and no limits of a single platform.
      It links to those pages
- [ ] The "Limitations" section of the module overview links to the page
- [ ] The page is first in the "Platform Notes and Known Limitations"
      slot of the module TOC page

---

## Example Documentation

**Template:** templates/example-documentation.qdoc (skeleton). The
`\example` command and the commands that go with it are described in
`skill-qdoc/references/page-structure.md`. The rules for the content are
R20-R23 in `skill-r-rules` (C4 in `skill-c-rules`). Group:
`\ingroup <module>-examples`. Use the group name that the module already
has. Older modules use `<module>_examples`.

**Page:** QDoc makes the page from the `\example` command.

**Purpose:** Example documentation describes a complete program that
runs. The program shows one Qt feature or pattern in a realistic
application. The code is the most important part of the page. The text
tells the reader whether the example is useful to them and where in the
code to look.

**Audience:** Developers who know roughly what they want to build and
want working code to study and change.

**Contents:**

1. An opening paragraph: what the example shows, which Qt classes or QML
   types do the main work, and why the example is worth reading. A
   developer can then decide quickly whether the example is useful to
   them.
2. A screenshot of the running example.
3. The running instructions, usually from
   `\include examples-run.qdocinc`. They then stay correct for every IDE
   that Qt supports.
4. A "What to Look For" section with typically two or three
   subsections. A complex example can have a few more. Each one points
   to one place in the code that shows the idea, with one or two
   sentences about what to notice. The section does not describe every
   file.
5. "Platform Notes": where the example runs, and any limitations,
   permissions, or differences between backends.
6. Links to the related how-to, the conceptual article, and the main
   class reference.

**Demos:** A demo is a small, complete application, not an example of
one feature. It uses the same template with one more section,
"Architecture": the main parts, which part owns which, and how the data
moves between them. It also uses a navigation category that keeps demos
apart from examples.

**Boundaries:** An example is not a tutorial, because it does not teach
step by step. It is not a how-to, because it does not cover one task.

**Definition of done:** The page has the 11 required elements of Qt's
"Writing Example Documentation" guidelines: the title, the example page,
the brief, the category, the image, an overview that states the goal and
the technologies, the running instructions, the platform notes, the main
content, the links, and the license notice. The example code builds
without warnings.
