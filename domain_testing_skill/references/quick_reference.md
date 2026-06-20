# Domain Testing & BVA Quick Reference

## Domain Testing Checklist

### For String Inputs
- [ ] Empty string `""`
- [ ] Whitespace only `"   "`
- [ ] Single character `"A"`
- [ ] Minimum valid length
- [ ] Maximum valid length
- [ ] One over maximum length
- [ ] Unicode characters (Vietnamese: `ắ`, `ế`, `ồ`)
- [ ] HTML injection `<script>alert(1)</script>`
- [ ] SQL injection `' OR 1=1 --`
- [ ] Very long string (1000+ chars)
- [ ] String with leading/trailing spaces

### For Numeric Inputs
- [ ] Negative number
- [ ] Zero
- [ ] Positive minimum
- [ ] Positive typical
- [ ] Very large number
- [ ] Decimal / float
- [ ] Non-numeric string `"abc"`
- [ ] Empty / null

### For Email Inputs
- [ ] Valid email `user@domain.com`
- [ ] Missing `@` symbol
- [ ] Missing domain
- [ ] Missing TLD (`.com`)
- [ ] Missing local part
- [ ] Multiple `@` symbols
- [ ] Special chars in local part
- [ ] Duplicate (already exists)
- [ ] Very long email
- [ ] Empty string

### For Password Inputs
- [ ] Empty
- [ ] Below minimum length
- [ ] At minimum length
- [ ] Above minimum length
- [ ] Missing uppercase
- [ ] Missing lowercase
- [ ] Missing digit
- [ ] Missing special character
- [ ] Only special characters
- [ ] Contains spaces
- [ ] Very long password

### For Authentication/Authorization
- [ ] No token (anonymous)
- [ ] Invalid token (garbage)
- [ ] Expired token
- [ ] Token for role = "user"
- [ ] Token for role = "admin"
- [ ] Token with tampered role
- [ ] Token from deleted user

### For State Machines
- [ ] All valid transitions
- [ ] All invalid transitions
- [ ] Transitions from final states
- [ ] Same-state transitions
- [ ] Concurrent transitions

---

## BVA Template

```
Variable: [name]
Boundary: [min] to [max]

Test Points:
  min - 1  →  INVALID
  min      →  VALID (boundary)
  min + 1  →  VALID
  nominal  →  VALID
  max - 1  →  VALID
  max      →  VALID (boundary)
  max + 1  →  INVALID
```

---

## Common EShop Bug Patterns

Based on analysis of eshop-sut, these are the most common bug patterns to check:

### Security
- [ ] Password stored as plaintext (no bcrypt/hash)
- [ ] API endpoints missing `authenticateToken` middleware
- [ ] `authenticateToken` doesn't check `role === 'admin'` for admin APIs
- [ ] `PUT /api/users/me` allows changing `role` field
- [ ] SQL injection via string concatenation in queries
- [ ] XSS via `dangerouslySetInnerHTML`
- [ ] OTP with insufficient entropy (4 digits instead of 6)

### Functional
- [ ] Login attempt counter incrementing by 2 instead of 1
- [ ] Lock duration 180s (3 min) instead of 30s
- [ ] Cart `addToCart` always pushes new item instead of incrementing quantity
- [ ] Checkout accepts `total_amount` from client instead of calculating server-side
- [ ] Order state machine allows `canceled → delivered` transition
- [ ] User can cancel order in `shipping` status
- [ ] Product price returned as string for even IDs
- [ ] Product detail requires 2 clicks to add to cart
- [ ] CSV import not using transaction (no rollback on error)
- [ ] Coupon `min_order_amount` uses `>` instead of `>=`
- [ ] Coupon percent calculation formula is wrong

### UI/UX
- [ ] Missing confirm password field in registration
- [ ] Email input type="text" instead of type="email"
- [ ] Required fields missing `*` marker
- [ ] Submit button wrong color (red instead of blue)
- [ ] "Tổng tạm tính" instead of "Tổng cộng"
- [ ] "Thoát" instead of "Đăng xuất"
- [ ] Missing cart badge on navbar
- [ ] No confirm dialog when deleting from cart
- [ ] No +/- buttons for quantity adjustment
- [ ] Empty cart state missing illustration
- [ ] Multiple `<h1>` tags on same page
- [ ] Product images missing `alt` text
- [ ] Price shown as "VND" instead of "₫"
- [ ] Search result displayed with `dangerouslySetInnerHTML` (XSS)
- [ ] Mobile: image `resizeMode="stretch"` instead of "cover"
- [ ] Dashboard revenue calculated with `* 2` multiplier
