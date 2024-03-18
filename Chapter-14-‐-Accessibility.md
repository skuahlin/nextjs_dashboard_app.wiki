# Good practice

- Semantic HTML: Use `<input>` instead of `<div>`, so assistive technologies are able to focus on input fields
- set a `<label>` in the form fields to describe what should be done
- show an outline if a field is in the focus -> user should know where he is
- use [eslint for a static code check regarding accessibility rules](https://www.npmjs.com/package/eslint-plugin-jsx-a11y)

# Form validation
## Client-side
- Add `required` to `<input>` and `<select>` elements so the browser validates the form

## Server-side
- Form validation in the `action` to ensure data is correct
- pro: single source of truth
- use [`useFormState hook`](https://react.dev/reference/react-dom/hooks/useFormState) to link the form and the action
- add aria labels to support screen readers
   - `aria-describedby="id_of_the_error_message_element"` links the input element to the element containing the error message
   - `aria-live="polite"` makes the screen reader wait until the user stops correcting his error so he is not interuppted


