# Learning design

## The standard lesson

Each topic is split into subtopics. Every subtopic follows the same pattern:

1. **Key ideas** in plain language.
2. **Worked programs:** every line can be clicked for an explanation, and many programs can be run step by step, with a live table of variables, memory addresses, files or function calls. Some offer several runs with different inputs, such as "fopen fails", or a file that already has content.
3. **Simulators and labs** to experiment freely.
4. **Common pitfalls.**
5. **A formative quiz** with instant feedback: wrong attempts get a hint, and the answer can be revealed after trying.

A **final challenge** of 10 random questions (one attempt each) closes the topic, and a **My progress** page shows the student their record.

![Standard SCORM flow](../assets/figures/Fig_a_standard_SCORM_flow.png)

## The adaptive lesson (Topic 4)

- **Learning map:** the 13 subtopics are arranged in 5 prerequisite steps.
- **Pre-test:** one question per subtopic, one attempt each. A correct answer marks that subtopic as already mastered (optional).
- **Prerequisite gating:** a subtopic unlocks when the subtopics it depends on are finished.
- **Mastery check:** at least 60% right on the first try means *mastered*. Below that, the student gets 3 practice questions and needs 2 right on the first try. If still below, the subtopic is completed and *flagged for review*.
- **Recommender:** always suggests the next unlocked, unfinished subtopic.
- The **final challenge** unlocks once every subtopic is finished.

![Adaptive SCORM flow](../assets/figures/Fig_b_adaptive_SCORM_flow.png)

![Prerequisite map](../assets/figures/Fig_c_prerequisite_map.png)

## What is recorded

In Moodle (SCORM 1.2), each lesson reports:

- the score and completion status
- one *interaction* per question: the student's answer, the number of tries and wrong attempts, and whether the answer was revealed
- one *objective* per subtopic (in the adaptive lesson: passed = mastered, failed = needs review, incomplete = in progress)
- the student's place in the lesson, so they resume where they stopped

Outside Moodle, progress is saved in the browser's local storage on that device.
