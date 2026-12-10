# Frontend best practices

Ensure that frontend best practices are followed.

- Shared components: Reuse existing shared components before writing new ones. Anything that could be used in more than one place is built as a shared component and exported from the shared components location, not defined inline inside a page or feature. Keep components small and focused.
- States and accessibility: Handle loading, empty and error states. Keep the UI accessible: labelled controls, keyboard operation and visible focus.
- Styling and responsiveness: Use the project's existing styles, tokens and theme variables instead of one-off values, so theming keeps working. The layout must work on narrow screens with no horizontal overflow.
- State and types: Keep state as local as possible and derive values instead of duplicating them. Fetch server data through the existing API layer and its types. No `any` and no hand-copied response types.
- Cleanup: Close effects, listeners and event streams when a component unmounts.
- Security: Never inject unsanitized HTML. Never store tokens or secrets in browser storage. Client-side validation is a convenience; the server must still validate.
- Tests: New behaviour gets a test, and user flows get a browser test where the project has one.
