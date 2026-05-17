# Search Engine Optimization Task

**Task Type:** SEO/Performance  
**Priority:** Medium  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the SEO implementation]

## SEO Audit Results

**Current Score:** [X]/100
**Target Score:** [Y]/100

**Issues Found:**
| Issue | Severity | Page |
|-------|----------|------|
| [issue] | [High/Medium/Low] | [url] |
| [issue] | [High/Medium/Low] | [url] |

## Technical SEO Tasks

### On-Page SEO
- [ ] Title tags optimized
- [ ] Meta descriptions added
- [ ] Heading hierarchy correct
- [ ] Image alt text added
- [ ] Internal linking structure

### Technical
- [ ] Sitemap.xml generated
- [ ] robots.txt configured
- [ ] Canonical URLs set
- [ ] HTTPS enforced
- [ ] Page speed optimized

### Structured Data
- [ ] JSON-LD for [schema type]
- [ ] Open Graph tags
- [ ] Twitter cards
- [ ] Breadcrumb markup

## Implementation

### Sitemap Generation
```typescript
async generateSitemap(): Promise<string> {
  const pages = await getAllPages();
  const urls = pages.map(page => ({
    loc: `${BASE_URL}${page.path}`,
    lastmod: page.updatedAt,
    changefreq: page.changeFrequency,
    priority: page.priority || 0.5
  }));
  
  return generateXML(urls);
}
```

---

**Created:** [Date]
**Task ID:** [TASK-SEO-XXXX]