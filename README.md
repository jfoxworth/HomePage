# JoshuaFoxworth.com

Personal portfolio site built with React and Vite. It is a standard scrolling page made of separate section components, in order: a hero (name and tagline, with a slot reserved for a future 3D scene), certifications, Claude badges, experience (resume download and social links), projects, and education.

## Structure

- `src/App.jsx` stacks the sections.
- `src/sections/` holds one component per section (`Hero`, `Certifications`, `Badges`, `Experience`, `Projects`, `Education`), plus the shared `Reveal` and `SectionHeading` helpers.
- `src/data.js` holds all page content (certs, jobs, projects, education, links).
- `src/App.css` holds all styling.
- `public/badges/` holds badge images and the resume PDF.
- `src/components/` holds the earlier react-three-fiber particle-cross scene. It is currently unused and is intended as a starting point for the hero's 3D scene.

## Tech Stack

- React 19 + Vite
- Plain CSS (scroll-reveal via IntersectionObserver)
- Three.js / @react-three/fiber / @react-three/drei (for the upcoming hero scene)

## Development

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

Output goes to `dist/`.

## Deploy to S3

```bash
npm run build
aws s3 sync dist/ s3://joshuafoxworth.com --delete
aws cloudfront create-invalidation --distribution-id E3FN2L063AL5E5 --paths "/*"
```

## Hosting and HTTPS

Route 53 → CloudFront → S3 website

| Piece | Value |
| --- | --- |
| S3 bucket | `joshuafoxworth.com` (`us-east-2`, static website hosting) |
| CloudFront distribution | `E3FN2L063AL5E5` (`d2xlyjcslp3klj.cloudfront.net`) |
| Route 53 hosted zone | `Z0720991N42C082PL8EF` (`A` alias records for the apex and `www`) |
| Certificate (ACM, `us-east-1`) | `bc31c020-3707-4819-b698-2792652e1382`, covers `joshuafoxworth.com` and `*.joshuafoxworth.com` |
| Domain registrar | Namecheap |

CloudFront serves HTTPS and redirects HTTP to it. DNS records are managed in Route 53, not Namecheap.

### Certificate renewal

ACM renews the certificate automatically as long as it is attached to CloudFront and its validation `CNAME` stays in Route 53. **Do not delete the `_b4ced8a0….joshuafoxworth.com` record.**

Check status and expiry:

```bash
aws acm describe-certificate --region us-east-1 \
  --certificate-arn arn:aws:acm:us-east-1:005373810151:certificate/bc31c020-3707-4819-b698-2792652e1382 \
  --query 'Certificate.[Status,NotAfter,RenewalSummary.RenewalStatus]'
```

### If HTTPS stops working

1. `curl -I https://joshuafoxworth.com/` shows the error.
2. `dig +short NS joshuafoxworth.com` should list `awsdns` servers. If it lists Namecheap verification servers, the registrar has suspended the domain: verify the contact details in Namecheap.
3. If the certificate has expired, request a new one in `us-east-1` for both names with DNS validation, add its `CNAME` to Route 53, and select it in the CloudFront distribution once it is issued.
