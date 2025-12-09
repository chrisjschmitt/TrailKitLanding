# TrailKit Landing Page

A simple landing page for [TrailKit](https://gettrailkit.app) - Smart clothing recommendations for outdoor activities.

## Deploy to Vercel

1. Push this repo to GitHub
2. Go to [vercel.com/new](https://vercel.com/new)
3. Import this repository
4. Click Deploy
5. Add your domain (trailkit.ca) in Project Settings → Domains

## Connect TrailKit.ca Domain

In your Namecheap DNS settings:

```
Type: A
Host: @
Value: 76.76.21.21

Type: CNAME
Host: www
Value: cname.vercel-dns.com
```

## Form Backend Options

The form currently stores data in localStorage. To collect signups, connect one of:

1. **Google Forms** - Create a form and use the prefilled URL
2. **Formspree** - Add `action="https://formspree.io/f/YOUR_ID"` to the form
3. **Supabase** - Create a `signups` table and POST to it
4. **Mailchimp/ConvertKit** - Use their embed code or API

## Links

- **App**: https://gettrailkit.app
- **Email**: gettrailkit@gmail.com
- **TikTok**: @trailkit



