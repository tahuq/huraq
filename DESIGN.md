# huraq design notes

These design notes explain why huraq keeps its rrule report report sorted, small and free of runtime dependencies.

Goal: rrule report for calendar files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Lines longer than 75 octets must be folded, so this case is handled explicitly.
