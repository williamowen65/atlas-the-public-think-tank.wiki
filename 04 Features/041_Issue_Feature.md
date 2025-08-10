# Issue Feature

This document outlines how **Issues** are implemented within the platform.

## Overview

**Issues** are dedicated spaces for structured conversations around specific topics. They can be linked to a **parent issue** or a **parent solution**, creating a clear hierarchy for organizing related debates and ideas.

## Requirements

* **Topic-Focused** — Each issue centers on a single subject or question.
* **Nested References** — Issues can be arranged in a hierarchy:

  * **Parent References** — An issue can link to its parent issue or solution.

    * **Breadcrumb Trail** — Provides a navigable path back to the broader topic or solution.
  * **Child References** — An issue can link to child issues or solutions nested beneath it.
* **Voting** — Users can vote on issues using a **0–10 scale** to express importance or agreement.

## Implementation

* **Feed View** — Issues appear in the home page content feed.
* **Detail View** — Individual issue pages display full details, including comments, related child issues, and connected solutions.

## Example

* **Parent Issue:** *Improving Online Civic Engagement*
* **Child Issue:** *How to Encourage Respectful Debates?* (linked back to the parent issue for context and discoverability)

