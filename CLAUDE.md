# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an ADHD-friendly daily task board application built as a single-file HTML application. It's a Kanban-style task manager with features specifically designed to combat procrastination and help users with executive function challenges.

## Architecture

**Single-File Architecture**: The entire application exists in `daily-task-board-v24.html` with embedded CSS and JavaScript. There is no build process, bundling, or external dependencies.

**Key Components**:
- Vanilla JavaScript (no frameworks)
- LocalStorage for data persistence
- Drag-and-drop task management
- Four board columns: To Do, In Progress, Done, Archive

**Data Model**:
```javascript
// Task structure
{
  id: Number (timestamp),
  title: String,
  description: String,
  priority: 'high' | 'medium' | 'low',
  label: 'work' | 'life-admin' | 'none',
  goalId: Number | null,
  status: 'todo' | 'inprogress' | 'done' | 'archive',
  statusChangedAt: ISO timestamp,
  subtasks: Array<{id: Number, text: String, completed: Boolean}>
}

// Goal structure
{
  id: Number (timestamp),
  name: String,
  description: String,
  isQuarterly: Boolean
}
```

**LocalStorage Keys**:
- `dailyTasks`: Array of all tasks
- `goals`: Array of all goals
- `columnSorts`: Object storing sort preferences per column
- `dailyStats`: Session statistics (resets daily)

## Core Features

**Session Management** (lines 1485-1576):
- Tasks are locked until user starts a session
- Session statistics track task creation, completion, priority distribution
- Session summary modal displays accomplishments when session ends

**Smart Filters** (lines 1578-1625):
- "What is urgent?" - High priority tasks in To Do/In Progress
- "Soon to become urgent?" - Medium priority tasks 3+ days old
- "What can I chip away at?" - Tasks with subtasks
- Regular filters by label (Work, Life Admin)
- Goal-based filtering

**Aging Opacity System** (lines 1403-1417, 1827-1832):
- Tasks fade based on days in current status
- 0-2 days: 100% opacity
- 3-5 days: 70% opacity
- 6-10 days: 40% opacity
- 11+ days: 20% opacity
- Visual cue to highlight stale tasks

**Goals System** (lines 2044-2342):
- Quarterly goals (max 3) and backlog
- Tasks can be linked to goals
- Goals filter in main UI
- Side drawer for goal management

**Subtasks** (lines 1728-1806):
- Each task can have checkable subtasks
- Progress bar shows completion percentage
- Managed via view/edit modal

## Development Notes

**No Build Process**: Open the HTML file directly in a browser to run. All changes are made directly to the single HTML file.

**State Management**: All state is in-memory JavaScript variables synchronized to LocalStorage on every change. Changes persist across page refreshes.

**Modals**: The application uses two main modals:
- Add task modal (`#modal`) - lines 1151-1191
- View/edit task modal (`#view-modal`) - lines 1193-1247, with auto-save on all field changes

**Drag and Drop** (lines 1979-2021):
- Uses native HTML5 drag and drop API
- Status changes trigger `statusChangedAt` timestamp update
- Session stats updated on status transitions

**Critical Behavior**: When tasks change status via drag-and-drop, the `statusChangedAt` timestamp MUST be updated to ensure the aging opacity system works correctly. This is handled at line 2005.

## Common Patterns

**Rendering Pattern**:
1. Modify tasks array in memory
2. Call `saveTasks()` to persist to LocalStorage
3. Call `renderTasks()` to update UI
4. `renderTasks()` clears all columns and rebuilds from filtered/sorted task array

**Adding New Features**:
- New filters: Add to the filter dropdown HTML and implement filter logic in `renderTasks()` function
- New task properties: Update task creation in form submit handler (line 1366), add to `createCard()` display (line 1821)
- New UI elements: Add to HTML structure, style in `<style>` tag, wire up event handlers in `<script>` tag

**Date Handling**: Uses ISO timestamps for `statusChangedAt`. Calculate days difference in `getDaysInStatus()` function (line 1403).

## Key Functions

- `renderTasks()` (1903): Main render loop - filters, sorts, and displays all tasks
- `createCard(task)` (1821): Generates DOM element for a single task card
- `saveTasks()` (1351): Persists tasks to LocalStorage
- `openViewModal(id)` (1630): Opens task detail/edit modal with auto-save
- `startSession()` / `endSession()` (1485, 1507): Session lifecycle management
- `renderGoals()` (2067): Renders goals in side drawer
- `getDaysInStatus(task)` (1403): Calculates age of task in current status
