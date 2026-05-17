# Mobile Responsive Design Task

**Task Type:** Frontend Development  
**Priority:** High  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the mobile responsive implementation]

## Target Devices

| Device | Width | Viewport |
|--------|-------|----------|
| Mobile | < 576px | [viewport settings] |
| Tablet | 576px - 992px | [viewport settings] |
| Desktop | > 992px | [viewport settings] |

## Breakpoints

```css
/* Mobile first */
.element { /* Base styles */ }

/* Tablet */
@media (min-width: 576px) { }

/* Desktop */
@media (min-width: 992px) { }

/* Large Desktop */
@media (min-width: 1200px) { }
```

## Layout Specifications

### Mobile Layout
- Single column
- Full-width elements
- Touch-friendly targets (min 44px)
- Simplified navigation

### Tablet Layout
- Two-column grid where appropriate
- Sidebar collapsible
- Optimized spacing

### Desktop Layout
- Multi-column layout
- Persistent sidebar
- Expanded content area

## Touch Interactions

| Element | Touch Action |
|---------|--------------|
| Buttons | Tap, long-press |
| Swipeable | Horizontal swipe |
| Pull-to-refresh | Vertical pull |
| Context menu | Long-press |

## Performance Requirements

- [ ] First paint < [X] seconds on 3G
- [ ] No horizontal scroll
- [ ] Images lazy-loaded
- [ ] Fonts preloaded

---

**Created:** [Date]
**Task ID:** [TASK-RESP-XXXX]