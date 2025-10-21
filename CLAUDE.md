# Bash Commands

- Always check what commands are available in ./package.json file before running.
- Use `bun` instead of `npm`.
- Use `bunx` instead of `npx`.
- Never use the git commit command after a task is finished.

# Code Style

- Prefer returning error object instead of throwing errors to avoid the use of try/catch blocks.
- All functions should have clear and concise comment explaining what the do and what parameters it takes as well as what they are used for.
- No need to use React.memo(), useMemo() or useCallback() as react compiler is enabled and it will take care of those types of optimizations.
- Never call electron IPC directly from React Components, they should always go through a hook.

# Planning phase

- When explicity asked to plan or output a plan, put all plans in the ./specs folder at the root of the project. The naming convention should be something like 010-<feature-name>-<version>.md. Analyze all the name of existing plans and increment the prefix number of the highest plan by 10 for the new plan.


# Animations Guidelines
 
## Keep your animations fast
 
- Default to use `ease-out` for most animations.
- Animations should never be longer than 1s (unless it's illustrative), most of them should be around 0.2s to 0.3s.
 
## Easing rules
 
- Don't use built-in CSS easings unless it's `ease` or `linear`.
- Use the following easings for their described use case:
  - **`ease-in`**: (Starts slow, speeds up) Should generally be avoided as it makes the UI feel slow.
    - `ease-in-quad`: `cubic-bezier(.55, .085, .68, .53)`
    - `ease-in-cubic`: `cubic-bezier(.550, .055, .675, .19)`
    - `ease-in-quart`: `cubic-bezier(.895, .03, .685, .22)`
    - `ease-in-quint`: `cubic-bezier(.755, .05, .855, .06)`
    - `ease-in-expo`: `cubic-bezier(.95, .05, .795, .035)`
    - `ease-in-circ`: `cubic-bezier(.6, .04, .98, .335)`
 
  - **`ease-out`**: (Starts fast, slows down) Best for elements entering the screen or user-initiated interactions.
    - `ease-out-quad`: `cubic-bezier(.25, .46, .45, .94)`
    - `ease-out-cubic`: `cubic-bezier(.215, .61, .355, 1)`
    - `ease-out-quart`: `cubic-bezier(.165, .84, .44, 1)`
    - `ease-out-quint`: `cubic-bezier(.23, 1, .32, 1)`
    - `ease-out-expo`: `cubic-bezier(.19, 1, .22, 1)`
    - `ease-out-circ`: `cubic-bezier(.075, .82, .165, 1)`
 
  - **`ease-in-out`**: (Smooth acceleration and deceleration) Perfect for elements moving within the screen.
    - `ease-in-out-quad`: `cubic-bezier(.455, .03, .515, .955)`
    - `ease-in-out-cubic`: `cubic-bezier(.645, .045, .355, 1)`
    - `ease-in-out-quart`: `cubic-bezier(.77, 0, .175, 1)`
    - `ease-in-out-quint`: `cubic-bezier(.86, 0, .07, 1)`
    - `ease-in-out-expo`: `cubic-bezier(1, 0, 0, 1)`
    - `ease-in-out-circ`: `cubic-bezier(.785, .135, .15, .86)`
 
 
## Hover transitions
 
- Use the built-in CSS `ease` with a duration of `200ms` for simple hover transitions like `color`, `background-color`,`opacity`.
- Fall back to easing rules for more complex hover transitions.
- Disable hover transitions on touch devices with the `@media (hover: hover) and (pointer: fine)` media query.
 
## Accessibility
 
- If `transform` is used in the animation, disable it in the `prefers-reduced-motion` media query.
 
## Origin-aware animations
 
- Elements should animate from the trigger. If you open a dropdown or a popover it should animate from the button. Change `transform-origin` according to the trigger position.
 
## Performance
 
- Stick to opacity and transforms when possible. Example: Animate using `transform` instead of `top`, `left`, etc. when trying to move an element.
- Do not animate drag gestures using CSS variables.
- Do not animate blur values higher than 20px.
- Use `will-change` to optimize your animation, but use it only for: `transform`, `opacity`, `clipPath`, `filter`.
- When using Motion/Framer Motion use `transform` instead of `x` or `y` if you need animations to be hardware accelerated.
 
## Spring animations
 
- Default to spring animations when using Framer Motion.
- Avoid using bouncy spring animations unless you are working with drag gestures.


# Next.js

## Hydration Error
If you get this kind of error: "Hydration failed because the server rendered HTML didn't match the client" and it's to do with classNames. Wrap the className with the `cn` function from `@/lib/utils`.

# Performance Optimization Patterns

## Task Store Subscriptions

- **NEVER** subscribe to the entire tasks Map using `taskManagement.use.tasks()` in components that render lists or need counts
- **ALWAYS** use granular selector hooks for specific data:
  - `useActiveTaskCount()` - for counting active tasks
  - `useRunningTaskCount()` - for counting running tasks
  - `useArchivedTasksExist()` - for checking if archived tasks exist
  - `useTaskIds()` - for getting filtered task IDs
  - `useGroupedTasks()` - optimized for structural changes only

## Creating Store-Level Selectors

When creating new hooks that need to access multiple tasks:
1. Use `useSyncExternalStore` directly with `useTaskManagementStore.subscribe`
2. Implement reference caching to prevent unnecessary re-renders
3. Follow the pattern from `use-active-task-count.ts` or `use-task-cost.ts`
4. Note: `useTaskSelector` is only for single-task subscriptions, not store-wide queries

# Project Sepecifics
- Always check what react hooks already exists before adding new ones.

## UI Guidelines

**IMPORTANT**: These guidelines only apply when making any visual modifications or implementing new UI features as well as email templates.

### UI Feedback Iteration Loop

When making any UI changes, you MUST follow this iterative process to ensure the UI meets requirements:

1. **Make Initial Changes**: Implement the requested UI modifications in the code.

2. **Start Development Server**: Ensure the app is running (use `bun dev` if not already running).

3. **Navigate and Capture**:
   - Use `browser_navigate` to open the relevant page
   - Use `browser_snapshot` to capture the accessibility tree (preferred) or `browser_take_screenshot` for visual inspection

4. **Test Responsive Design**:
   - Use `browser_resize` to test common breakpoints:
     - Mobile: 375x667 (iPhone SE)
     - Tablet: 768x1024 (iPad)
     - Desktop: 1920x1080 (Full HD)
   - Use `browser_take_screenshot` after each resize to capture the layout
   - Visually inspect each screenshot to verify:
     - Layout adapts correctly at each size
     - No content overflow or cut-off elements
     - Text remains readable and properly sized
     - Interactive elements are appropriately sized for touch/click
     - Navigation adapts (hamburger menu on mobile, full nav on desktop, etc.)

6. **Interact and Test**:
   - Use `browser_click`, `browser_type`, `browser_hover` to test interactions
   - Use `browser_take_screenshot` AFTER each interaction to verify:
     - Dropdowns open correctly and display all options
     - Modals appear centered and with proper backdrop
     - Tooltips show in the correct position
     - Form validation messages appear and are styled correctly
     - Error states display with appropriate visual feedback
     - Hover states activate and look correct (desktop only)
   - Test keyboard navigation if applicable and screenshot focused states

6. **Identify Issues**:
   - List any problems, misalignments, or deviations from requirements
   - Note any responsive design issues
   - Document any accessibility concerns

7. **Iterate**:
   - If issues are found, make the necessary code changes
   - Return to step 3 and repeat the loop
   - Continue until the UI matches the desired outcome

8. **Final Verification**:
   - Take final screenshots at all breakpoints
   - Ensure all interactive elements work as expected
   - Verify animations follow the Animation Guidelines
   - Check that hover states work correctly on desktop (with `@media (hover: hover)`)

9. **Cleanup**:
   - Use `browser_close` to shut down the Playwright browser
   - Use `lsof -ti:PORT | xargs kill` to terminate any development servers started for testing
   - Verify servers are stopped by checking port availability

### Testing Checklist

For every UI change, verify:
- ✓ Visual appearance matches requirements
- ✓ Spacing and alignment are correct
- ✓ Typography is consistent with design system
- ✓ Colors match the design tokens
- ✓ Interactive elements respond to user actions
- ✓ Animations are smooth and follow guidelines (0.2s-0.3s, ease-out)
- ✓ Responsive design works at mobile, tablet, and desktop sizes
- ✓ Hover states are disabled on touch devices
- ✓ Reduced motion is respected for accessibility
- ✓ No hydration errors occur

### Example Workflow

```
1. Edit component file to add new button
2. Navigate to page: browser_navigate("http://localhost:3000/settings")
3. Take screenshot: browser_take_screenshot()
4. Observe: Button is too small and wrong color
5. Edit component to fix size and color
6. Take new screenshot: browser_take_screenshot()
7. Observe: Button looks good at desktop
8. Resize: browser_resize(375, 667)
9. Take mobile screenshot: browser_take_screenshot()
10. Observe: Button text wraps incorrectly
11. Edit component to fix mobile layout
12. Take final screenshots at all breakpoints
13. Verify: All issues resolved, UI is complete
14. Cleanup: browser_close() and kill any dev servers
```

### Key Principles

- **Never assume** your changes are correct without visual verification
- **Always test** responsive behavior at multiple screen sizes
- **Iterate quickly** - make small changes and verify frequently
- **Be meticulous** - check every detail before considering the work complete
- **Document issues** - clearly state what you observe and what needs fixing
