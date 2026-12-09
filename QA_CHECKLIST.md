# Pet Place - Manual QA Test Checklist

## 1. Local Storage & Resilience
- [ ] **TC-01 (Corrupted Cart Storage):** Set pet_place_cart in DevTools Local Storage to {broken_json and reload. Verify the app falls back to DEFAULT_CART without crashing.
- [ ] **TC-02 (Persistence):** Add items to Cart and Wishlist, reload the page, and confirm items and currency selection persist.

## 2. XSS & Input Sanitization
- [ ] **TC-03 (PawBot Input):** Send <script>alert(1)</script> in PawBot chat. Verify it renders as escaped text rather than executing JavaScript.
- [ ] **TC-04 (Lost & Found Bulletin):** Submit a Lost/Found report containing HTML tags in the name or description. Verify tags are escaped on the rendered card.

## 3. Navigation & Keyboard Accessibility
- [ ] **TC-05 (Escape Key Closing):** Open Cart drawer, Quick View modal, Booking Wizard, and PawBot window individually and press Esc. Verify each closes cleanly.
- [ ] **TC-06 (Mobile Drawer Sync):** Toggle mobile navigation menu on viewports < 768px, click backdrop or navigation link, and verify drawer and backdrop close while restoring body scroll.

## 4. Form Validation & PawBot Order Tracking
- [ ] **TC-07 (Booking Date & Contact):** Open Vet Booking Wizard. Verify past dates are disabled (min = today), invalid email formats are blocked, and phone numbers with fewer than 7 digits trigger an error toast.
- [ ] **TC-08 (PawBot Order ID Extraction):** Type 'Where is my order ORD-9824-77?' in PawBot. Verify the action button passes ORD-9824-77 into the Live Order Tracker.
