# Image Optimization Task

**Task Type:** Performance Optimization  
**Priority:** Medium  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the image optimization system]

## Image Types

| Type | Format | Max Size | Quality |
|------|--------|----------|---------|
| Hero images | WebP/JPEG | [X]KB | [Y]% |
| Thumbnails | WebP | [X]KB | [Y]% |
| Avatars | WebP | [X]KB | [Y]% |
| User uploads | Original/Optimized | [X]KB | [Y]% |

## Optimization Pipeline

### Upload Processing
1. Receive original image
2. Validate format (jpg, png, gif, webp)
3. Generate optimized versions
4. Create thumbnails
5. Store all versions
6. Generate responsive srcset

### Image Versions
```typescript
const sizes = [
  { name: 'thumb', width: 150, height: 150 },
  { name: 'small', width: 400 },
  { name: 'medium', width: 800 },
  { name: 'large', width: 1200 },
  { name: 'original', width: null }  // Keep original
];

for (const size of sizes) {
  const optimized = await sharp(input)
    .resize(size.width, size.height, { fit: 'inside' })
    .webp({ quality: 80 })
    .toBuffer();
  
  await storage.store(`${name}-${size.name}.webp`, optimized);
}
```

## Responsive Images

```html
<img 
  src="medium.webp"
  srcset="small.webp 400w, medium.webp 800w, large.webp 1200w"
  sizes="(max-width: 600px) 100vw, 50vw"
  alt="[description]"
/>
```

## CDN Configuration

- [ ] Cache-Control: public, max-age=31536000
- [ ] Image CDN with automatic optimization
- [ ] WebP/AVIF auto-conversion
- [ ] Lazy loading by default

---

**Created:** [Date]
**Task ID:** [TASK-IMG-XXXX]