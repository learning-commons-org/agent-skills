# Using data: k12-adapting-materials-standards

When the Learning Commons Knowledge Graph tools are connected, the claims below come from them,
not recall. Each entry's Fallback applies whenever its data isn't there: the tools aren't
connected, or a tool returns nothing, including for a subject, grade, or curriculum it doesn't
serve. The skill still runs either way. When the teacher supplies a standard's text,
the tool is still called and its result checked against the teacher's copy; where they differ,
the teacher's copy wins.

## The lesson the teacher names

- **Tools:** `find_curriculum_lessons`, with the lesson's curriculum position or title from the teacher's request. `find_materials_for_lesson`, with `materialSource` including 'lesson' and 'activity'.
- **Grounds:** the lesson the teacher names instead of attaching: its title, the standards it teaches, and what its teacher materials say, used as the resource to adapt.
- **Why:** the adaptation has to start from the student work the lesson contains. A title or a remembered version rebuilds a task the curriculum never set.
- **Extract:** title and the standard codes, which supply the source standard when the teacher names none; the tasks, directions, and any assessment or rubric of the part named, in full. When several lessons match, the one the teacher confirms.
- **Fallback:** the lesson's text comes from the teacher; without it, the resource was not seen.

## The target standard's demands

- **Tools:** `find_standard_statement`, called with the target standard's code from the teacher's request. `find_learning_components_from_standard`, for the same standard.
- **Grounds:** what the target standard says, including each sub-standard and each actor it names, and its learning components, used for deciding every demand the adapted task and rubric must cover.
- **Why:** authentic alignment changes what students do to match every demand the standard bundles, not just the label. Without the authoritative text and components, the skill adapts toward its memory of a code and can drop a sub-part, or one of the actors the standard names, without saying so.
- **Extract:** the statement text and every sub-standard's text, verbatim; all learning components, verbatim.
- **Fallback:** the standard's text comes from the teacher's copy, else general knowledge, and is unsourced. The skill breaks the statement text into parts itself; that breakdown is its own, not documented components.

## What changes from the source standard

- **Tools:** `find_standard_statement` and `find_learning_components_from_standard`, called for the source standard, whose code comes from the resource's printed alignment or the teacher's request.
- **Grounds:** the source standard's text and components, set against the target's from the entry above, used for deciding what in the student work has to change and what already meets the target.
- **Why:** the job is a move from one standard to another, so the question is what changes in the student work between the two. Knowing that difference lets the skill target its changes and keep what already works, instead of rediscovering the delta each run or rewriting the resource wholesale.
- **Extract:** the source statement and components, verbatim, only to compare; no crosswalk text is returned.
- **Fallback:** when the resource names no source standard, the comparison is against what the resource has students do; the source claims are not documented.

## Where the standards sit in their progression

- **Tools:** `find_standards_progression_from_standard`, for the target standard with `direction` 'backward', and for the source standard with 'forward'.
- **Grounds:** the standards just before the target and just after the source, used for deciding what the target presumes and what the source never asked.
- **Why:** a move between standards can span several steps. Without the progression, a wide step reads as one change, or a prerequisite students already have gets added.
- **Extract:** code and statement text of each returned standard, verbatim.
- **Fallback:** the neighbors come from general knowledge and are unsourced.

## What doing the verb looks like in student work

- **Tools:** `find_materials_for_lesson`, for a lesson that teaches the target standard, with `materialSource` including 'activity'. `find_learning_components_from_standard`, same call as the target-standard entry.
- **Grounds:** sample student responses from the curriculum's teacher materials, and the components that make up the verb, used for deciding what the task must make students produce and what the success criteria reward.
- **Why:** the standard's verb ("combine," "evaluate," "justify") has to show up in what students produce, and the success criteria have to reward it. Without grade- and subject-specific examples of the verb done right, the objective can carry the right verb while the task can still be completed without doing it.
- **Extract:** one to three sample responses from activities aligned to the target standard, paraphrased briefly, with the lesson they came from.
- **Fallback:** an exemplar written from general knowledge; it is a predicted response, unsourced.
