# Frontend Assets and Views

- Read repository and application instructions first.
- The frontend build uses Vite, Tailwind CSS 3, and JavaScript modules; inspect `package.json`, `vite.config.js`, and `tailwind.config.js` before changing the build pipeline.
- Trace each Blade view from its route/controller or Filament component. A view file existing does not prove that it is rendered.
- Preserve route names, form field names, validation error rendering, CSRF tokens, localization, and server-side authorization.
- Do not put secrets or trusted business rules in client-side JavaScript. Client-side checks are usability features, not security controls.
- Avoid adding dependencies or changing the build toolchain without explicit need. Run the production asset build when the environment allows.
- Check responsive behavior, accessibility labels, keyboard navigation, empty states, and error states for user-facing changes.
