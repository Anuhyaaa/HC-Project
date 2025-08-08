### client/src/pages/ThankYou.jsx — confirmation page

What it does
- Shows a success message after registration.
- Fires a confetti animation once using `canvas-confetti` inside `useEffect`.
- Has a button to go back home.

Origins
- `Navbar` → `src/components/Navbar.jsx`
- Icons → `lucide-react`
- Confetti → `canvas-confetti` library.

Line-by-line
- Line 1: Import `useEffect` (to trigger confetti after mount).
- Line 2: Import `Link` for navigation.
- Line 3: Import icons `CheckCircle, Home, Heart, Mail, Calendar` from `lucide-react`.
- Line 4: Import `confetti` function from `canvas-confetti` library.
- Line 5: Import `Navbar` component.
- Line 7: Start `ThankYou` component function.
- Lines 8–19: `useEffect` to run confetti once after the page loads.
  - Line 9: `setTimeout` to delay 500ms.
  - Lines 10–15: Fire confetti with options (count, spread, origin, colors).
  - Line 18: Cleanup: clear the timer when component unmounts.
- Lines 21–121: Return the page UI.
  - Line 22: Container with gradient background.
  - Line 23: Render `<Navbar />` at top.
  - Lines 25–27: Page content wrapper and spacing.
  - Lines 28–37: Success icon area with a nested heart badge.
    - Line 31: Green check icon.
  - Lines 39–48: Main message: title and supporting text.
  - Lines 51–91: “What happens next?” box.
    - Lines 55–64: Step 1 (Review Process) with mail icon.
    - Lines 67–75: Step 2 (Orientation) with calendar icon.
    - Lines 79–88: Step 3 (Start Making Impact) with heart icon.
  - Lines 94–102: Button back to home with a home icon.
  - Lines 104–117: Contact info with email and phone links.
- Lines 120–121: Close component and export default.

