# File Upload Implementation Task

**Task Type:** Feature Development  
**Priority:** High  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the file upload feature]

## Upload Requirements

**Allowed File Types:**
- [ ] Images: [jpg, png, gif, webp]
- [ ] Documents: [pdf, doc, docx]
- [ ] Other: [zip, csv]

**File Size Limits:**
| User Tier | Max Size | Max Files |
|-----------|----------|-----------|
| Free | [5MB] | [3] |
| Pro | [25MB] | [20] |
| Enterprise | [100MB] | [100] |

## Upload Flow

### Client-Side
1. User selects file(s)
2. Validate file type and size
3. Show upload progress
4. Display preview for images

### Server-Side
1. Receive file stream
2. Validate file type (don't trust client)
3. Scan for malware
4. Generate unique filename
5. Store to [S3/GCS/local]
6. Create database record

## Implementation

### Upload Handler
```typescript
async uploadFile(file: File): Promise<UploadResult> {
  // Validate
  const allowedTypes = ['image/jpeg', 'image/png'];
  if (!allowedTypes.includes(file.type)) {
    throw new ValidationError('Invalid file type');
  }
  
  if (file.size > MAX_SIZE) {
    throw new ValidationError('File too large');
  }
  
  // Generate unique path
  const ext = path.extname(file.name);
  const filename = `${uuid()}${ext}`;
  const key = `uploads/${userId}/${filename}`;
  
  // Upload to storage
  await storage.upload(key, file.buffer);
  
  // Create record
  const record = await db.files.create({
    userId,
    filename,
    key,
    size: file.size,
    mimeType: file.type
  });
  
  return record;
}
```

## Security

- [ ] Server-side validation (never trust client)
- [ ] File type validation by magic bytes
- [ ] Malware scanning
- [ ] Signed URLs for access
- [ ] Rate limiting per user
- [ ] Quota enforcement

---

**Created:** [Date]
**Task ID:** [TASK-UPLOAD-XXXX]