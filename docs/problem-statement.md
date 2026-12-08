# Problem Statement · Hospital Management System

## Workflow constraint

A shared front-desk view can expose clinical information to staff who only need to coordinate a visit.

The key handoff is **reception → clinician → diagnostic staff**. The system must preserve enough context after each transition for the next operator to validate what happened.

## Where failure matters

Clinical exposure, duplicate queue admission, inappropriate exception, known identifier guessed without assignment can affect authoritative records or operator trust. In a role play, ask users to perform a recovery scenario before approving the interaction design.

## Acceptance outcome

A receptionist moves a fictional patient through check-in while only assigned care staff see the encounter.
