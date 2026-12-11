AWS S3 Static Website Demo
Project overview
This is a beginner-friendly, working static website prototype prepared to demonstrate the basic idea of hosting a website with Amazon S3. It uses HTML, CSS and JavaScript. The deployment checklist on the page is interactive and updates its progress as tasks are completed.

Important: This repository contains the website source files. It is not already deployed to AWS. A live AWS demo URL can only be shared after you deploy it in your own AWS account.
Files
- index.html – website content
- styles.css – page styling and responsive layout
- script.js – interactive deployment checklist
Run locally
1. Download or clone this repository.
2. Open index.html in a web browser.
3. Tick the deployment checklist items to test the interaction.
Deploy using the AWS Management Console
1. Sign in to the AWS Management Console and open Amazon S3.
2. Create a bucket with a globally unique name.
3. Open the bucket's Properties tab.
4. Under Static website hosting, choose Edit, enable it, and set index.html as the index document.
5. Upload index.html, styles.css and script.js to the bucket.
6. Configure access using the AWS guidance below, then open the bucket's Static website hosting endpoint.
Access and security note
For a quick learning demonstration using the S3 website endpoint, the bucket must allow public read access to the website objects. This requires changing the relevant Block Public Access settings and adding a bucket policy. Do this only for a dedicated demo bucket containing public website files. Never put private data, credentials, or personal documents in it.

For a production-style setup, keep S3 Block Public Access enabled and serve the site through Amazon CloudFront with Origin Access Control (OAC). CloudFront also provides HTTPS. Follow the current AWS documentation before changing bucket permissions.
Example bucket policy for a public learning demo
Replace YOUR_BUCKET_NAME with your actual bucket name. Apply this only to the dedicated public demo bucket after reviewing the security warning above.
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadForDemoWebsite",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME/*"
    }
  ]
}
Optional deployment using AWS CLI
After installing and configuring the AWS CLI with your own account, run these commands from this project folder. Replace the bucket name with your own.
aws s3 sync . s3://YOUR_BUCKET_NAME --exclude ".git/*" --exclude "README.md"
The bucket must already exist and be configured for website hosting. Do not share your AWS access keys or secret keys.
What this project demonstrates
- Static website files and browser-based interaction
- Basic object-storage website deployment workflow
- S3 bucket configuration concepts
- Awareness of public access, least privilege and secure hosting options
Author
Sathya K

GitHub: https://github.com/Sathyak-k
