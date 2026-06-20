# Host a Static Website using AWS S3

A simple static website hosted directly on Amazon S3, using S3's built-in static website
hosting feature — no EC2 instance or web server required.

## Architecture

Browser → S3 Bucket (Static Website Hosting enabled) → index.html / error.html served directly

## AWS Services Used
- **S3** — bucket configured for static website hosting, with a public-read bucket policy

## Folder Structure
- `index.html` — homepage
- `error.html` — custom 404 page
- `screenshots/` — proof of working setup

## Steps Performed
1. Created an S3 bucket (`zaid-cloud-task-website`) in the `ap-south-1` region.
2. Unchecked "Block all public access" on the bucket to allow public read access.
3. Uploaded `index.html` and `error.html` to the bucket root.
4. Enabled **Static website hosting** under the bucket's Properties tab, setting
   `index.html` as the index document and `error.html` as the error document.
5. Attached a bucket policy granting public `s3:GetObject` access on all objects in the bucket.
6. Verified the site by visiting the S3 website endpoint URL.

## Bucket Policy Used
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::zaid-cloud-task-website/*"
    }
  ]
}
```

## Live Site
http://zaid-cloud-task-website.s3-website.ap-south-1.amazonaws.com

## Screenshots
See `/screenshots` folder:
1. Bucket created with "Block all public access" unchecked
2. Files uploaded to the bucket (index.html, error.html)
3. Static website hosting enabled, showing the endpoint URL
4. Bucket policy applied
5. Live site open in browser at the S3 endpoint
6. error.html displayed when visiting a non-existent path

## Notes / Limitations
- S3 static website hosting only serves content over HTTP, not HTTPS. Adding a CloudFront
  distribution in front of the bucket would enable HTTPS and CDN caching — noted here as a
  possible improvement, not implemented in this task.

## Cleanup
Bucket objects were removed after grading/review to avoid unnecessary cost.
