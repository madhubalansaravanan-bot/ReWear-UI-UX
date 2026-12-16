# ReWear Component Specifications

Use Auto Layout and reusable components in Figma. Create variants for states rather than detached copies.

## Buttons
### Primary button
- Height: 48 px (minimum touch target 44 px)
- Horizontal padding: 20 px
- Fill: Forest Green `#245C45`
- Text: White, Inter SemiBold 14 px
- Radius: 12 px
- Variants: Default, Pressed, Disabled, Loading

### Secondary button
- Height: 48 px
- Fill: White or Cream
- Border: 1 px Border token
- Text: Forest Green
- Radius: 12 px
- Variants: Default, Pressed, Disabled

## Product card
- Image: 4:5 ratio where practical
- Radius: 16 px
- Content padding: 8–12 px
- Include: product name, brand (if available), price, condition, wishlist action
- Keep condition visible as text: Like New / Good / Used
- Wishlist icon touch target: at least 44 × 44 px

## Search field
- Height: 44–48 px
- Radius: 12 px
- Fill: Cream or White
- Border: Border token
- Include search icon and helpful placeholder text
- Include focused and populated variants

## Category chip
- Height: 32–36 px
- Pill radius
- Selected: Forest Green fill with white text
- Unselected: Cream or White fill with Charcoal text and subtle border

## Condition badge
- Compact pill with text label
- Use consistent labels: Like New, Good, Used
- Never rely on color alone to communicate condition

## Seller information row
- Avatar: 40–48 px
- Seller name and rating
- Optional verified indicator
- Keep verification distinct from rating

## Bottom navigation
- Five destinations: Discover, Browse, Sell, Saved, Profile
- Use consistent icon size and label placement
- Active destination: Forest Green
- Inactive destinations: Muted Text
- Ensure each destination has a clear selected state

## Chat message
- Distinguish sent and received messages by alignment and surface color
- Keep message text readable and timestamps secondary
- Offer card should show amount and status, with Accept / Reject actions when relevant

## Order tracking step
- Show step title, status text, and optional timestamp
- Completed, current, and pending states must each have text labels
- Use a vertical timeline with clear progress connection

## Form field
- Label above input
- Helper or validation text below when needed
- Height: 48 px minimum
- Include default, focused, filled, error, and disabled variants
