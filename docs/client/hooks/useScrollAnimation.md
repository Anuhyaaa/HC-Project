### client/src/hooks/useScrollAnimation.js — reveal on scroll

What it does
- Gives you a `ref` you attach to any element. When that element scrolls into view, it adds the CSS class `visible` to it.

How it works
- Uses the browser’s `IntersectionObserver` to detect when the element is visible.
- When visible: `element.classList.add('visible')`.

Where the effects are styled
- `src/index.css` defines classes like `.scroll-fade-in` and `.scroll-slide-left` and their `.visible` variations.
- You put both the base class and the ref on the element, e.g. `ref={myRef}` and `className="scroll-fade-in"`.

Line-by-line
- Line 1: Import React hooks: `useEffect` (side effects), `useRef` (store a DOM reference).
- Line 3: Export a function `useScrollAnimation(threshold = 0.1)` with default threshold 10% visibility.
- Line 4: Create `elementRef = useRef(null)` to hold a reference to the target element.
- Line 6: Start an effect that sets up and cleans up the observer.
- Lines 7–16: Create an `IntersectionObserver` which receives entries as elements intersect the viewport.
  - Lines 9–13: For each entry, if the element is intersecting, add the `visible` class.
  - Line 15: Pass the `threshold` config to the observer.
- Lines 18–21: If the ref has an element, start observing it.
- Lines 23–27: Cleanup: unobserve the element when unmounting or changing.
- Line 28: Dependency array `[threshold]` so observer resets if threshold changes.
- Line 30: Return the ref so caller can attach it to an element.

