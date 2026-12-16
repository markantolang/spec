# How the Markanto specification is written

Rules for writing and reviewing `spec.md`, from version 0.6.0 on. A writer and a reviewer can check each of them
line by line.

Precedents, read at their sources:

- CommonMark 0.31.2 (`spec.txt`): definitions in declarative sentences, each term defined once at its first use
  ("A [line ending](@) is …", line 310), conditions as numbered or lettered lists (left-flanking delimiter run, the 17
  emphasis rules, `spec.txt:6210–6297`), an example right after the rule it shows.
- ECMA-262 2026, "Algorithm Conventions" (`spec.html:979`): algorithms are numbered lists of steps. The rule of one
  action per step (§4.2) is Markanto's own, stricter than ECMA-262.
- Lima's specification: British spelling. Its long procedure steps are the counter-example: one step there holds many
  rules (`lima-spec.md` §2, step 1 of the reader), and a rule-id gate cannot see them apart.

## 1. What the specification holds

1. The language only: what a text means, how a reader finds that meaning, and the canonical form a writer gives it.
2. No process text: no build steps, acceptance criteria, open questions, oracle commands or plans. They go to the
   implementation's `CONFORMANCE.md`, its test READMEs or its issue list.
3. No history outside the section "Changes from …" near the start. A rule never says what it was before.
4. No reasons inside rules. Each exception's gain stands in its table row. A longer reason, if one is needed, gets a
   paragraph marked "Rationale", after the rule's examples.
5. No implementation advice. "A reader may …" appears only where the language leaves a real choice open (resource
   limits, position units of a binding).

## 2. Delta over the baseline

1. Markanto's baseline is CommonMark 0.31.2 plus the pinned GFM profile. A chapter opens with the baseline sections it
   extends, cited as "CommonMark §4.3" or "GFM §6.5" with a link.
2. A chapter states only what differs. Text that the baseline already says is cited, never repeated or paraphrased.
3. A baseline example is cited by suite and number: "CommonMark example 28", "GFM example 491".
4. A rule about a baseline construct uses the baseline's terms, and where it depends on a reader's behaviour, cites
   the source line of that reader in the form `blocks.c:<line>`. It is never stated as a wider Markanto list.

## 3. Sentences

1. **Definitions are declarative,** in CommonMark's form: "A lined container is …". A defined term is bold where it is
   defined, and nowhere else. Each term is defined once.
2. **One rule per sentence.** A sentence that holds "and" between two conditions with different outcomes is two
   sentences.
3. **Present tense, indicative:** "A `:::` line opens a fenced container." Not "will open", not "should open".
4. **"must" only for implementations and authors' tools,** lowercase, without RFC 2119 capitals, as CommonMark: "A
   reader must report …". A rule of the language itself is a statement of fact ("is", "reads as").
5. **Short sentences.** As a guide, at most about 25 words. A list replaces a chain of clauses.
6. **No hedging words:** "usually", "normally", "generally", "basically", "simply", "note that", "of course".
7. **Consistent words:** one word for one thing. "reads as" for the reading of a source, "writes" for the canonical
   form, "warns" for a warning. Never alternate "is parsed as", "is interpreted as", "becomes".

## 4. Procedures

1. **Order, precedence and state are numbered procedures** in the imperative, as ECMA-262: "1. Read the opener's TYPE."
2. **One action per step.** A step may hold one condition and its action ("If the line is blank, close the
   container."). A second condition is a second step or a lettered sub-step.
3. **A step names what it reads and what it changes,** with the names used in the data model (chapter 7) and
   the baseline's terms (open block, container block, delimiter stack).
4. **Every step has an end.** A procedure that loops says when it stops. A procedure that can fail says what happens
   then, in its own step (the fallback, §6).
5. **No lookahead over lines.** A procedure decides with the current line and what is open. A step that would need a
   later line is a design fault, not a wording problem.
6. **A procedure starts with its trigger:** "When a paragraph is finalised, …" or "At a block start, …", naming one of
   the extension points of the reader (block start, paragraph finalisation, inline special character, delimiter
   processing, postprocessing).

## 5. Examples

1. Every rule has an executable example. The example form is defined once, in the specification's section on
   examples; this guide does not repeat it.
2. An example follows the rule it shows, not the end of the chapter.
3. An example that shows a fallback has exactly one fault.
4. An example's id names its section and what it shows (`lined.unclosed`, `heading-id.trailing-space`), so that a
   failing id says where to look.
5. An example is minimal: no word, line or construct the rule does not need.

## 6. Chapters of Markanto's own constructs

Each own construct gets the same order of sections, so that a reader finds each part in the same place:

1. **Baseline.** The baseline sections it extends, and the baseline's reading of the same text in one sentence.
2. **Definition.** Declarative: what the construct is, in the data model's terms.
3. **Reading.** The procedure, with its trigger (§4.6).
4. **Fallback.** Which of the two kinds of `spec.md` §1.2 applies: A, not recognised, the text reads as in the
   baseline; B, recognised with a faulty part, the part stays text where it stands. Each fallback warns, and the
   warning names its code.
5. **Canonical form.** What the writer writes for each tree of this construct.
6. **Examples.** Interleaved with 2–5 as §5.2 says; this heading collects only what fits nowhere above.

## 7. Tables

1. **The exception table is an index.** Each row has a name, the baseline section, a short gain, a link to its
   procedure and an example id. A cell decides nothing: conditions live in the procedure.
2. A table that does decide (a precedence table) has one example per row and no condition that its procedure does
   not also state.
3. Cells are short phrases, not sentences. A cell that needs two sentences becomes a paragraph under the table.

## 8. Spelling and notation

1. **British spelling:** recognise, normalise, behaviour, colour, centre, finalise. The list in this file decides
   where a word has both forms; a word not listed takes the Oxford English Dictionary's `-ise` form.
2. **No serial comma** ("Linux, macOS and Windows"), unless a list would be ambiguous without it.
3. **Straight quotes and apostrophes** only (`'`, `"`). No typographic quotes or dashes in the source of the
   specification; an en dash may stand in a range of numbers (`0–9`).
4. **Characters** as `U+0020`, with a name on first use in a section: "U+0009 (tab)". A character in source text is
   in code font: `` ` ``, `***`.
5. **Node names and fields** in code font, as the data model spells them: `blockQuote`, `list.tight`.
6. **Section references** as `§4.2`; to the baseline as "CommonMark §4.2".
7. **Numbers:** digits for every count and measure ("3 backticks", "1 space"), words only at the start of a sentence.
8. **Headings** in sentence case: "Lined containers", not "Lined Containers".

## 9. Review checklist

A reviewer of a chapter checks, in this order:

1. Every rule has an example that runs, and every example belongs to a rule.
2. No sentence repeats or paraphrases the baseline.
3. No procedure step holds two actions or two conditions.
4. No table cell decides.
5. No process text, history or reason inside a rule.
6. Terms, spelling and notation as §8.
