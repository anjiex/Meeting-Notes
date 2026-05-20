# Meeting-Notes
Helps create meeting notes
Markdown
# MeetingFlow

AI-assisted meeting continuity and documentation tool.

---

# Overview

MeetingFlow helps organizations preserve institutional knowledge across recurring meetings by organizing agendas, discussion topics, action items, and historical context into structured records.

The system is intentionally AI-agnostic and compatible with any AI assistant or workflow.

Instead of replacing human meeting notes, MeetingFlow strengthens continuity between meetings by surfacing unresolved tasks, historical context, and follow-up needs.

---

# Core Workflow

## Before the Meeting

MeetingFlow prompts users with questions such as:

- What is this meeting about?
- Is this part of an ongoing committee or project?
- Would you like to reference previous meeting notes?
- Would you like to upload prior meeting minutes or supporting documents?

The system then:

- Retrieves related historical notes
- Identifies unresolved action items
- Surfaces pending decisions
- Generates a structured agenda
- Creates an AI-ready context packet

---

## After the Meeting

Users can upload:

- Meeting minutes
- Transcripts
- Notes
- Supporting documents

MeetingFlow then:

- Structures the meeting record
- Extracts action items
- Identifies follow-up responsibilities
- Tracks unresolved topics
- Generates continuity notes for the next meeting

---

# Supported Meeting Structure

MeetingFlow is designed for complex recurring meetings with layered discussion topics and long-term continuity.

Supported sections include:

- Call to Order
- Roll Call
- Upcoming Events
- Marketing Schedule
- Current Projects
- Upcoming Projects
- Assessments
- Community Partnerships
- Outreach Opportunities
- Collaboration Opportunities
- Open Floor Discussion
- Adjournment
- Next Meeting

Nested subtopics and project tracking are fully supported.

---

# Example Workflow

## Pre-Meeting Prompt

```bash
meetingflow prep
```

Interactive prompts:

```text
What is this meeting about?
> Interpretation Committee

Would you like to reference previous meeting notes?
> Yes

Upload previous meeting minutes? (optional)
> /minutes/april-2026.md
```

Generated briefing:

```md
# Meeting Brief

## Previous Discussion Highlights

- NIC Fest planning updates ongoing
- Sponsorship confirmations pending
- Wyoming Walks collaboration proposed
- Airport collaboration feasibility discussion active

## Outstanding Action Items

- Allison:
  - Send Zak Pullen bios and headshots to NJ

- Margaret:
  - Reach out to Wyoming Walks

- NJ:
  - Coordinate airport slideshow additions
  - Research 3D scan upload pricing

## Pending Decisions

- Bounce castle insurance feasibility
- Sam’s Club vs Queen B sponsorship support
- Museum partnership prioritization

## Suggested Agenda

1. NIC Fest updates
2. July exhibition preparation
3. Community partnerships
4. Accessibility initiatives
5. Future outreach opportunities
```

---

# Action Item Tracking

MeetingFlow extracts and tracks unresolved responsibilities across meetings.

Example:

```md
# Outstanding Action Items

## Marketing

- Finalize Gala save-the-date mailers
- Continue membership drive push before July 1 pricing increase

## Exhibitions

- Confirm installation schedule for July exhibitions
- Obtain font files for exhibit vinyl production

## Partnerships

- Follow up with Wyoming Walks
- Continue airport collaboration discussions
```

---

# Continuity Intelligence

Before future meetings, MeetingFlow can automatically generate:

```md
# Items Requiring Follow-Up

## Awaiting Responses

- Mary:
  - Interpretive elements for traveling exhibition

- Nimi McConigley:
  - Exhibition scheduling updates

## Upcoming Deadlines

- NIC Fest:
  - June 4-7

- Summer Reception:
  - July 17

## Pending Approvals

- Sponsorship selections
- Publication planning structure
```

---

# Design Philosophy

MeetingFlow is intentionally AI-neutral.

Compatible with:

- ChatGPT
- Claude
- Gemini
- Local LLMs
- Traditional manual workflows

The tool focuses on:

- Continuity
- Institutional memory
- Structured documentation
- Long-term project tracking
- Reduced repeated discussion

---

# Future Features

- Searchable archive
- Markdown exports
- PDF exports
- Shared committee workspaces
- AI-generated agenda suggestions
- Transcript parsing
- Calendar integration
- GitHub integrations
- Notion integrations
- Timeline visualization
- Action item reminders

---

# Example Use Cases

- Museum committees
- Nonprofit boards
- Creative organizations
- Event planning teams
- Academic departments
- Municipal committees
- Long-term project teams

---

# Vision

Organizations lose momentum when institutional knowledge is fragmented across emails, documents, and memory.

MeetingFlow creates continuity between meetings so conversations can build over time instead of restarting from scratch.
